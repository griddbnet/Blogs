---
name: griddb-sql
description: Write correct GridDB SQL for the griddb MCP server (read_query, list_tables, describe_table). Use whenever querying GridDB, especially time-series bucketing, timestamps, anomalies, gaps, or stats.
---

# GridDB SQL

GridDB SQL is **not** Postgres or MySQL. Most failures come from guessing another dialect. Follow these rules and you'll get it right on the first try.

Verified against GridDB CE 5.9 through the `griddb/mcp_server` JDBC server.

## Ground rules

- Use only the griddb MCP tools. Do not write scripts or use the terminal to query or post-process data.
- Push the work into SQL (aggregates, percentiles, window functions). Don't pull thousands of raw rows and do math yourself.
- No `WITH` / CTEs. Use subqueries in `FROM` (they need an alias) or scalar subqueries.
- `GROUP BY` takes **column names or SELECT aliases only**, never expressions. Alias the expression, then group by the alias.
- Names with `-`, `.`, `/`, or a leading digit must be double-quoted: `SELECT * FROM "meal-planner"`.

## Timestamps (the #1 source of errors)

Literals must be ISO 8601 with a `T`. A space fails.

```sql
TIMESTAMP('2020-07-12T00:00:00Z')        -- yes
TIMESTAMP('2020-07-12T00:00:00.000Z')    -- yes
TIMESTAMP('2020-07-12T00:00:00-07:00')   -- yes, with offset
TIMESTAMP('2020-07-12')                  -- yes, date only (UTC midnight)
TIMESTAMP('2020-07-12 00:00:00')         -- NO: parse error
ts >= '2020-07-12T00:00:00Z'             -- NO: no implicit string to timestamp
```

| Want | GridDB | Not |
|---|---|---|
| Hour of a timestamp | `EXTRACT(HOUR, ts)` | `EXTRACT(HOUR FROM ts)`, `HOUR(ts)` |
| Truncate to hour | `TIMESTAMP_TRUNC(HOUR, ts)` | `DATE_TRUNC('hour', ts)` |
| Add / subtract time | `TIMESTAMP_ADD(DAY, ts, -7)` | `ts - INTERVAL '7 days'`, `NOW() - 1` |
| Difference | `TIMESTAMP_DIFF(MINUTE, ts1, ts2)` (ts1 - ts2) | `DATEDIFF`, `ts1 - ts2` |
| Format | `STRFTIME('%Y-%m-%d %H:00', ts)` | `DATE_FORMAT`, `TO_CHAR` |
| Epoch ms | `TO_EPOCH_MS(ts)`, `TO_TIMESTAMP_MS(n)` | `UNIX_TIMESTAMP` |
| Build one | `MAKE_TIMESTAMP(2020, 7, 12, 10, 30, 0)` | |
| Now | `NOW()` | `CURRENT_TIMESTAMP` |

`EXTRACT` fields: `YEAR MONTH DAY HOUR MINUTE SECOND MILLISECOND DAY_OF_WEEK (0=Sun) DAY_OF_YEAR`. Most time functions take an optional timezone last argument, e.g. `EXTRACT(HOUR, ts, '-07:00')`.

### Displayed times are in the MCP server's local timezone

Stored values are UTC, but the server returns raw timestamps converted to the local timezone of the machine running it, with no offset shown. Filters you write are interpreted as given (UTC with `Z`). So a `ts` that displays as `2020-07-11 17:00` may really be `2020-07-12T00:00Z`.

- To show unambiguous UTC, select `CAST(ts AS STRING)` → `'2020-07-12T00:00:00.000Z'`.
- To find the display offset, run once: `SELECT ts, CAST(ts AS STRING) FROM <table> LIMIT 1`.
- Always state the timezone when reporting times to the user.

## Time bucketing: GROUP BY RANGE

GridDB's native time-series aggregation. Prefer it over `UNION ALL` per hour or client-side loops.

```sql
SELECT ts, AVG(co), MAX(co), COUNT(*)
FROM device
WHERE ts >= TIMESTAMP('2020-07-12T00:00:00Z')
  AND ts <  TIMESTAMP('2020-07-13T00:00:00Z')
GROUP BY RANGE(ts) EVERY(1, HOUR)
```

Hard rules (each one is an error if broken):

- **Parentheses required:** `RANGE(ts)`. `RANGE ts` is a syntax error, even though some docs show it.
- **WHERE must bound the time column on both sides**, with constants or constant expressions: `ts >= X AND ts < Y` or `ts BETWEEN X AND Y`. A lower bound alone fails.
- **No other grouping columns.** `GROUP BY RANGE(ts) EVERY(...), device_id` fails. For per-device buckets, filter one device per query (`WHERE device_id = 'd1' AND ...`), or use the `TIMESTAMP_TRUNC` pattern below.
- Units: `DAY HOUR MINUTE SECOND MILLISECOND`. No `WEEK`, `MONTH`.
- No window functions or subqueries in the SELECT list.

Behavior to know:

- Select the time column **bare** (`ts`). It becomes the bucket start. Wrapping it (`CAST(ts AS STRING)`, `STRFTIME`, `TO_EPOCH_MS`) does **not** give the bucket start; it gives some row's raw timestamp. Report bucket times from bare `ts`, and convert using the offset trick above.
- Empty buckets come back as rows with NULL aggregates. Add `FILL(NONE)` to drop them, `FILL(LINEAR)` or `FILL(PREVIOUS)` to interpolate.
- `EVERY(1, DAY)` aligns days to UTC midnight. For local days pass an offset: `EVERY(1, DAY, '-07:00')`.
- `HAVING`, `ORDER BY` on aliases, and other `WHERE` filters (`AND device_id = 'd1'`) all work.
- Aggregates allowed: `AVG COUNT MIN MAX SUM STDDEV VARIANCE MEDIAN`, etc.

To filter buckets, wrap it:

```sql
SELECT * FROM (
  SELECT ts, AVG(co) AS avg_co FROM device
  WHERE ts >= TIMESTAMP('2020-07-12T00:00:00Z') AND ts < TIMESTAMP('2020-07-13T00:00:00Z')
  GROUP BY RANGE(ts) EVERY(1, HOUR)
) x WHERE avg_co > 0.008
```

### Multi-device buckets: TIMESTAMP_TRUNC + alias

```sql
SELECT CAST(TIMESTAMP_TRUNC(HOUR, ts) AS STRING) AS hr, device_id, AVG(temp), COUNT(*)
FROM sensors
WHERE ts >= TIMESTAMP('2020-07-12T00:00:00Z') AND ts < TIMESTAMP('2020-07-13T00:00:00Z')
GROUP BY hr, device_id
ORDER BY hr, device_id
```

Works for `MINUTE/HOUR/DAY/MONTH/YEAR` buckets, gives UTC string labels, and allows extra grouping columns. Empty buckets are simply absent. For "hour of day" profiles: `SELECT EXTRACT(HOUR, ts) AS h, AVG(temp) FROM t GROUP BY h ORDER BY h`.

## Window functions

```sql
LAG(x [, offset [, default]]) OVER (PARTITION BY ... ORDER BY ...)
```

Supported: `ROW_NUMBER LAG LEAD AVG COUNT MAX MIN SUM STDDEV VARIANCE` with `OVER (PARTITION BY ... ORDER BY ...)`.

- **Only one window function per SELECT.** `LAG(...) OVER(...), LEAD(...) OVER(...)` together fails ("Too many window functions"). Use separate subqueries.
- **No frame clause.** `ROWS BETWEEN ...` is a syntax error. No moving averages via frames.
- Window functions can't be combined with `MEDIAN` or `PERCENTILE_CONT` in the same SELECT.
- **Quirk:** `CAST(ts AS STRING)` or `STRFTIME` in the same SELECT as a window function returns NULL. Select bare `ts AS t` inside a subquery and cast it outside.

Gap detection (verified):

```sql
SELECT CAST(t AS STRING) AS resumed_at, gap_min FROM (
  SELECT ts AS t,
         TIMESTAMP_DIFF(MINUTE, ts, LAG(ts) OVER (PARTITION BY device_id ORDER BY ts)) AS gap_min
  FROM sensors
) x
WHERE gap_min > 15
```

## Statistics and anomalies

Available: `AVG MIN MAX SUM COUNT STDDEV (sample) STDDEV_POP VARIANCE VAR_POP MEDIAN PERCENTILE_CONT`.

- `PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY co)`. **One per SELECT**; get Q1 and Q3 from two subqueries.

Z-score outliers in one query:

```sql
SELECT CAST(d.ts AS STRING) AS t, d.co, (d.co - s.mu) / s.sd AS z
FROM device d, (SELECT AVG(co) AS mu, STDDEV(co) AS sd FROM device) s
WHERE d.co > s.mu + 2 * s.sd
ORDER BY z DESC
```

IQR threshold:

```sql
SELECT q3.v + 1.5 * (q3.v - q1.v) AS upper_fence
FROM (SELECT PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY co) AS v FROM device) q1,
     (SELECT PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY co) AS v FROM device) q3
```

Scalar subqueries work in WHERE: `WHERE co > (SELECT AVG(co) + 2*STDDEV(co) FROM device)`.

## Discovering data

- Table type: `SELECT table_name, table_optional_type FROM "#tables"` (TIMESERIES or COLLECTION). Metatable names must be double-quoted.
- Columns and types: `SELECT * FROM "#columns" WHERE table_name = 'device'`, or the `describe_table` tool.
- Time span first, before any range query: `SELECT COUNT(*), CAST(MIN(ts) AS STRING), CAST(MAX(ts) AS STRING) FROM device`.
- In a TIMESERIES table, the first column is the TIMESTAMP row key (usually `ts`).
- In JOINs, qualify every shared column (`d.ts`), or you get "Multiple column matched".

## Other dialect notes

- `LIMIT n [OFFSET m]`, not `TOP`.
- `CASE WHEN ... THEN ... ELSE ... END`, `COALESCE`, `IFNULL`, `NULLIF` all work.
- Booleans are `TRUE`/`FALSE` (BOOL type) and can be grouped on directly.
- String functions: `LENGTH LOWER UPPER SUBSTR REPLACE INSTR TRIM PRINTF`. Concatenate with `||`.
- `read_query` only accepts statements starting with `SELECT`.

## When a query fails

Read the error code. Don't cycle through other dialects:

- `SQL_COMPILE_SYNTAX_ERROR ... near "FROM"`: you used `EXTRACT(x FROM ts)`. Use a comma.
- `SQL_COMPILE_FUNCTION_NOT_FOUND`: non-GridDB function. Check the table above.
- `Unacceptable timestamp string`: missing `T` or bad format.
- `Illegal type conversion`: comparing a timestamp to a string or number. Wrap the literal in `TIMESTAMP('...')`.
- `Grouping key must be column or column reference`: group by an alias, not an expression.
- `WHERE clause must be specified` / `Upper boundary condition ... not specified`: GROUP BY RANGE needs both time bounds.
- `Too many window functions`: split into subqueries.
