# GridDB Cloud v3.3: Free Plan on Azure Marketplace, GridDB 6.0, and Columnar Indexes

GridDB Cloud v3.3 is out, and it brings a few changes worth walking through. The Free plan now lives on the Azure Marketplace with no time limit (terms and conditions apply), and the database engine underneath has been upgraded to GridDB 6.0, which adds a new columnar index type for analytical queries.

In this post, we will sign up for the new Free plan, go over a few first-time setup gotchas, connect with both the Web API and the native Java client, test columnar indexes on a 10.5 million row table (where a query went from about 4 minutes to about 1 second), and finally upgrade from Free to Pay-As-You-Go.

Let's begin.

## Signing Up for the Free Plan

Previously, you signed up for the GridDB Cloud Free plan directly through Toshiba. With v3.3, signup goes through the Azure Marketplace like the paid plans. Search for GridDB Cloud in the Marketplace, pick the **Free** plan, and subscribe. Once Azure finishes provisioning, click **Open SaaS Account on publisher's site** to finish setting up your account.

![Free and Pay-As-You-Go plans in the Azure Marketplace](images/01-free-plan-options.png)

Here is what the Free plan gives you:

- Shared vCPU and RAM
- Up to 10 GB of storage
- Up to 3,000 DB requests per 10 minutes
- No predetermined expiration date

If you're new to Azure, you can try all of this at little to no cost. A new Azure free account comes with a $200 credit to use within 30 days. The credit can't be used on Marketplace offers, and Azure requires a pay-as-you-go account for Marketplace purchases, so expect to upgrade your account (with a card on file) before subscribing to the GridDB Cloud Free plan. The Free plan itself is still $0, and any remaining credit carries over, so you can put it toward an Azure VM to host your app. You can also skip the VM and connect straight from your local machine, which is what we do in this post. If you do create a VM, shut it down or delete it when you're finished, since usage beyond your credit is billed to your card.


Note: there is no option to migrate data from another instance during Free plan signup. If you are coming from an older GridDB Cloud Free instance, plan on moving your data yourself (the GridDB Cloud CLI is handy for this).

## First-Time Setup Gotchas

Before connecting anything, you need to whitelist your IP address and create a database user. There are a few rough edges here that can cost you some time, so let's go through them.

### 1. Whitelisting Your IP Address

There are two separate allow lists under **Network Access**: **WebAPI Access** and **GridDB Access**. WebAPI Access is for HTTP requests, and GridDB Access is for the native clients (Java, Python, C, JDBC).

Adding your IP to WebAPI Access works right away.

![WebAPI Access allow list](images/04-webapi-access-whitelist.png)
 Adding it to GridDB Access, on the other hand, fails with this error:

```
The provider file is not found or invalid format.
```

![Error when whitelisting on the GridDB Access tab](images/02-griddb-access-provider-error.png)

The fix is to go to the cluster's **Overview** page first and click the refresh button next to **Notification Provider URL for external connection**. This generates the provider URL. After that, whitelisting on the GridDB Access tab works.

![Notification Provider URL for external connection with its refresh button](images/03-external-provider-url-refresh.png)

### 2. Creating a Database User

Head to **GridDB Users** and click **Create Database User**. The dialog pre-fills a username prefix for you, something like:

```
s01hmknk1m-
```

![Create Database User dialog with the lowercase prefix](images/05-create-user-lowercase-prefix.png)

This prefix is shown in all lowercase, but the real prefix is mixed case. Once the user was created, the actual username was:

```
S01HMkNk1m-israel
```

If you copy the prefix from the dialog, your logins will fail. Copy the username from the user list after it has been created instead.

### 3. Granting Database Access

A new database user has no access to any database. Open the user from the list, select your database, choose a permission (ALL or READ), and click **Add Permission**. Without this step, connections with that user are rejected.

![Database permission granted to the new user](images/06-user-permission-granted.png)

## Connecting to GridDB Cloud

With setup done, let's make sure we can actually talk to the database.

### Web API

Let's start with a sanity check using cURL. Your GridDB WebAPI URL is shown on the cluster's Overview page:

```bash
$ curl -i -u 'YOUR_USER:YOUR_PASSWORD' \
  https://cloudXXXX.griddb.com:443/griddb/v2/gs_clustermfcloudXXXX/dbs/YOUR_DB/checkConnection
HTTP/1.1 200 OK
```

A `200 OK` with an empty body means your IP, user, and permissions are all set.

The [GridDB Cloud CLI tool](https://www.griddb.net/en/blog/griddb-cloud-cli/) works too:

```bash
$ griddb-cloud-cli checkConnection
200 OK
```

Note: the CLI caches an auth token in `~/.config/griddb-cloud-cli/token.json`. If you change the credentials in your config and start getting `401` errors, move that file out of the way so the tool fetches a fresh token.

### Native Java Client

Here is the big one: the native client works on the Free plan. The old Free plan was limited to the Web API, so this is a nice upgrade.

You will need the Enterprise Edition client libraries, which you can download from the help section of the management portal. They come as RPMs. If you are not on a RHEL-based distro, you can extract them with `bsdtar` (or `rpm2cpio`):

```bash
$ bsdtar -xf griddb-ee-java-lib-*.rpm
$ ls usr/share/java/
```

Copy `gridstore.jar` and `gridstore-advanced.jar` (needed for SSL) into a `lib/` folder. Leave out `gridstore-conf.jar`; if it is on the classpath, the client looks for a `gs_client.properties` file and fails with:

```
[145044:JC_ILLEGAL_CONFIG] Config file not found in classpath (fileName=gs_client.properties)
```

Here is a single-file Java program that connects, creates a container, writes a row, and reads it back. With Java 11 or later, you can run it without a separate compile step.

```java
// Main.java
import com.toshiba.mwcloud.gs.*;
import java.util.Arrays;
import java.util.Properties;

public class Main {
    static String env(String k) {
        String v = System.getenv(k);
        if (v == null || v.isEmpty()) throw new IllegalStateException("Missing env var: " + k);
        return v;
    }

    public static void main(String[] args) throws Exception {
        Properties props = new Properties();
        props.setProperty("notificationProvider", env("GRIDDB_PROVIDER"));
        props.setProperty("clusterName", env("GRIDDB_CLUSTER"));
        props.setProperty("database", env("GRIDDB_DB"));
        props.setProperty("user", env("GRIDDB_USER"));
        props.setProperty("password", env("GRIDDB_PASS"));
        props.setProperty("sslMode", "PREFERRED");
        props.setProperty("connectionRoute", "PUBLIC");

        GridStore store = GridStoreFactory.getInstance().getGridStore(props);

        ContainerInfo info = new ContainerInfo(
                "java_conn_test",
                ContainerType.COLLECTION,
                Arrays.asList(
                        new ColumnInfo("id", GSType.INTEGER),
                        new ColumnInfo("msg", GSType.STRING)),
                true);

        Container<Integer, Row> c = store.putContainer("java_conn_test", info, false);

        Row row = c.createRow();
        row.setInteger(0, 1);
        row.setString(1, "hello from java");
        c.put(row);

        RowSet<Row> rs = c.query("SELECT *").fetch();
        while (rs.hasNext()) {
            Row r = rs.next();
            System.out.println("Read back: id=" + r.getInteger(0) + ", msg=" + r.getString(1));
        }

        store.close();
        System.out.println("Done. Connection works.");
    }
}
```

Set your connection details as environment variables and run it:

```bash
$ export GRIDDB_PROVIDER='<Notification Provider URL for external connection>'
$ export GRIDDB_CLUSTER=gs_clustermfcloudXXXX
$ export GRIDDB_DB=YOUR_DB
$ export GRIDDB_USER=YOUR_USER
$ export GRIDDB_PASS=YOUR_PASSWORD
$ java -cp "lib/*" Main.java
Read back: id=1, msg=hello from java
Done. Connection works.
```

A few notes:

- Use the **external connection** provider URL, not the regular Notification Provider URL.
- The provider URL contains `&` characters, so it must be wrapped in quotes. Make sure they are plain straight quotes; curly quotes picked up from copying and pasting end up inside the value and break the connection.
- If you get `TXN_CLUSTER_NAME_INVALID`, check your environment variables for stray quote characters. The good news is that this error means networking and SSL are working fine.

## GridDB 6.0: Columnar Indexes

GridDB Cloud v3.3 runs on GridDB 6.0, and the headline feature there is the columnar index. It is aimed at analytical queries such as aggregations: instead of reading whole rows, a query can read only the columns it needs. The [6.0 release notes](https://www.toshiba-sol.co.jp/en/pro/griddb/docs-en/v6_0/GridDB_ReleaseNotes.html) say it helps most on wide tables when a query only touches a few columns. Let's see how that holds up.

### Creating a Columnar Index

Here is the syntax from the [GridDB 6.0 SQL Reference](https://www.toshiba-sol.co.jp/en/pro/griddb/docs-en/v6_0/GridDB_SQL_Reference.html):

```sql
-- index specific columns
CREATE INDEX idx_name ON table_name USING COLUMNAR (col_a, col_b);

-- index every column
CREATE INDEX idx_name ON table_name USING COLUMNAR;

-- remove it
DROP INDEX idx_name ON table_name;
```

You can also add `ASYNC` to the end of the `CREATE INDEX` statement to have it return immediately and build the index in the background.

Columnar indexes can only be created through SQL. On GridDB Cloud, that means the Web API's `/sql/ddl` endpoint (or the query editor in the portal). With the CLI, use `sql ddl`:

```bash
$ griddb-cloud-cli sql ddl -s "CREATE INDEX idx_col ON kaggle USING COLUMNAR (device, temp, humidity, co)"
[{"status":1,"message":null,"stmt":"CREATE INDEX idx_col ON kaggle USING COLUMNAR (device, temp, humidity, co)"}]
```

Note: the **Indexes** section of the container page in the portal does not show columnar indexes, and its **Create Index** dialog only offers TREE.

![Indexes section showing no indexes](images/08-indexes-page-empty.png)

![Create Index dialog with only TREE available](images/09-create-index-tree-only.png)
 To confirm your columnar index exists, query the index metatable from the portal's query editor:

```sql
SELECT * FROM "#index_info" WHERE TABLE_NAME = 'kaggle';
```

![#index_info showing idx_col as a COLUMNAR index](images/10-index-info-columnar.png)

### Building a Test Table

Toshiba's own [GridDB V6 page](https://www.global.toshiba/jp/products-solutions/ai-iot/griddb/product/griddbv6.html) shows an aggregation over 10 billion rows of factory IoT data dropping from about 2,900 seconds to about 41 seconds. Columnar indexes shine on exactly that kind of data: wide tables with lots of rows, where a query only needs a few columns. So let's build one, and use the same query shape as their benchmark: a `SUM` of a few columns over a time range.

For the raw data, I used the [Environmental Sensor Telemetry](https://www.kaggle.com/) dataset from Kaggle, ingested with the CLI tool into a time series container named `kaggle` (329,314 rows).

![Schema of the kaggle container](images/07-kaggle-schema.png)

Rather than pushing millions of rows over the network, we can build the big table on the server with SQL. First, a table with 150 `DOUBLE` columns:

```sql
CREATE TABLE wide150 (ts TIMESTAMP PRIMARY KEY, device STRING, c001 DOUBLE, c002 DOUBLE, ..., c150 DOUBLE) USING TIMESERIES;
```

Then fill it from the Kaggle data, computing each column from one of the real sensor readings:

```sql
INSERT INTO wide150 SELECT ts, device, temp * 1.001 + 1, humidity * 1.002 + 2, co * 1.003 + 3, ... FROM kaggle;
```

And finally, double it several times, shifting the timestamps forward each round so the row keys never collide:

```sql
INSERT INTO wide150 SELECT TIMESTAMP_ADD(DAY, ts, 10), device, c001, c002, ..., c150 FROM wide150;
INSERT INTO wide150 SELECT TIMESTAMP_ADD(DAY, ts, 20), device, c001, c002, ..., c150 FROM wide150;
-- ...and so on, doubling the shift each time (40, 80, 160 days)
```

That leaves us with 10,538,048 rows across 152 columns, which takes up about 9.65 GB on disk. This ran on the same instance after upgrading it to Pay-As-You-Go (covered at the end of this post), for the extra storage headroom.

![wide150 with 10,538,048 rows](images/22-wide150-row-count.png)

### Gotchas When Building Big Tables in the Portal

A few things tripped me up here, so they are worth knowing before you try this yourself.

**A long query can show an error while it keeps running.** The bigger `INSERT ... SELECT` statements came back with "An internal server error occurred" and were marked as a failure in Query History.

![An INSERT reported as a failure](images/27-insert-internal-server-error.png)

But the query was still running on the server, and it showed up under **Running Queries** until it finished successfully:

![The same INSERT still running](images/21-running-queries-insert.png)

Before re-running anything that "failed", check Running Queries and the row count. Re-running a doubling `INSERT` that actually succeeded would quadruple your table.

**The Count checkbox runs your query twice.** The query editor's **Count** option (on by default) wraps your query in `SELECT COUNT(*) FROM (...)` and runs it again to show the total row count. On a big table, that doubles the work. Untick it when working with large tables or timing anything.

![The Count option's wrapper query in Running Queries](images/23-count-checkbox-wrapper-query.png)

**The query editor runs one statement at a time.** Pasting two statements returns `SQL_COMPILE_UNSUPPORTED: Multiple SQL statement is not supported`.

### Timing It with JDBC

At this size, the full scan takes longer than the portal is willing to wait, so I timed the query over JDBC instead. You need `gridstore-jdbc.jar` plus `gridstore-advanced.jar` (for SSL) from the same client library bundle; mixing versions gets you an error about `sslMode` needing an extra library. Here is a small program that runs a query a few times and prints how long each run took:

```java
// Bench.java
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.sql.*;

public class Bench {
    static String env(String k) {
        String v = System.getenv(k);
        if (v == null || v.isEmpty()) throw new IllegalStateException("Missing env var: " + k);
        return v;
    }

    public static void main(String[] args) throws Exception {
        int runs = args.length > 0 ? Integer.parseInt(args[0]) : 3;
        String sql = "SELECT SUM(c007), SUM(c075), SUM(c143) FROM wide150 "
                   + "WHERE ts BETWEEN TIMESTAMP('2020-01-01T00:00:00Z') AND TIMESTAMP('2030-01-01T00:00:00Z')";

        String url = "jdbc:gs:///" + env("GRIDDB_CLUSTER") + "/" + env("GRIDDB_DB")
                + "?notificationProvider=" + URLEncoder.encode(env("GRIDDB_PROVIDER"), StandardCharsets.UTF_8)
                + "&sslMode=PREFERRED&connectionRoute=PUBLIC";

        Class.forName("com.toshiba.mwcloud.gs.sql.Driver");
        try (Connection conn = DriverManager.getConnection(url, env("GRIDDB_USER"), env("GRIDDB_PASS"))) {
            for (int i = 1; i <= runs; i++) {
                try (Statement st = conn.createStatement()) {
                    st.setQueryTimeout(0);
                    long t0 = System.nanoTime();
                    try (ResultSet rs = st.executeQuery(sql)) {
                        while (rs.next()) { }
                    }
                    System.out.printf("Run %d: %,d ms%n", i, (System.nanoTime() - t0) / 1_000_000);
                }
            }
        }
    }
}
```

Note that the provider URL has to be URL-encoded when it goes into the JDBC URL. It uses the same environment variables as the earlier `Main.java`, and runs the same way:

```bash
$ java -cp "lib/*" Bench.java 3
```

### Results

First, the baseline with no index, then the same query after creating the columnar index on just the columns it uses:

```sql
CREATE INDEX idx_w150 ON wide150 USING COLUMNAR (ts, c007, c075, c143) ASYNC;
```

With `ASYNC`, the build runs in the background, and you can watch its progress in the `#background_info` metatable:

![Columnar index build progress](images/24-columnar-build-progress.png)

![idx_w150 confirmed in #index_info](images/25-index-info-wide150.png)

And here are the numbers:

![JDBC timing results without and with the columnar index](images/26-jdbc-bench-results.png)

![graph](images/184x_faster.png)

| | No index | Columnar index |
|---|---|---|
| Run 1 | 234,703 ms | 1,565 ms |
| Run 2 | 64,586 ms | 1,276 ms |
| Run 3 | 368,631 ms | 1,270 ms |
| Median | 234.7 s | 1.28 s |

![graph](images/184x_faster_medians.png)

That is roughly **184x faster** comparing medians, and still about 41x faster comparing the slowest indexed run against the fastest full scan. All six runs returned identical sums.

`EXPLAIN ANALYZE` in the portal confirms the index did the work: the scan step shows `SCAN_CONTAINER_COLUMN` reading 81 columnar segments of `idx_w150`, with a scan time of 1,102 ms, 82,509,824 for `dataStoreAccess`, and about 40 MB of working memory. That lines up with the roughly 1.3 seconds JDBC measured once the network round trip is added.

The consistency is just as interesting as the speed. Without the index, the full scan swung anywhere from about one minute to six minutes depending on what happened to be in memory and what else was running on the shared cluster. With the index, every run landed between 1.3 and 1.6 seconds.

### What Does It Cost?

- **Build time:** building `idx_w150` on 10.5 million rows took several minutes. For large tables, use `ASYNC` and keep an eye on `#background_info`.
- **Disk:** columnar indexes are compressed and cheap to store. They only cover the columns you choose.
- **Memory:** queries using the index needed about 40 MB of working memory.

### Takeaways

- Columnar indexes are built for wide tables with many rows, where queries only touch a few columns. On that kind of workload, our test query went from minutes to about a second.
- They are easy to add: one `CREATE INDEX ... USING COLUMNAR` statement, no changes to your queries.
- You need to create and verify them through SQL, since the portal does not show them.
- According to the GridDB Cloud release notes, columnar indexes are not included in export/import or the data migration service, so you will need to recreate them after moving data.

## Upgrading from Free to Pay-As-You-Go

Last up, the upgrade path. When you outgrow the Free plan, you can move to Pay-As-You-Go without a migration. In the Azure portal, open your GridDB Cloud SaaS resource, click **Change plan**, select **Pay-As-You-Go**, and confirm. After a moment, you get a "SaaS subscription plan changed!" notification.

![Change plan dialog](images/17-change-plan-dialog.png)

![Plan changed notification](images/18-plan-changed-notification.png)

The upgrade happens in place:

- Same cluster and same database
- All data is still there (our `kaggle` table still returned 329,314 rows)
- Existing connections keep working (`checkConnection` returned `200 OK` without any config changes)
- Storage jumps from 10 GB to 100 GB, and the request limit goes from 3,000 to 10,000 per 10 minutes

![Subscription now on Pay-As-You-Go](images/19-payg-subscribed.png)

Pay-As-You-Go is metered, so keep an eye on usage once you switch. Here is the pricing listed on the plan:

- Requests: $0.012 per 100 requests
- Storage: $0.002 per GB per hour
- Data out: $0.09 per GB
- Data in: $0.0025 per MB

Note: treat the upgrade as one-way. I tried changing the plan back to Free afterwards, and the request just sat in Azure's activity log as "Accepted" without ever completing.

![Downgrade requests stuck at Accepted](images/20-downgrade-stuck-accepted.png)

## Conclusion

And with that, we have covered the main changes in GridDB Cloud v3.3: a Free plan with no time limit on the Azure Marketplace, native client access on that Free plan, GridDB 6.0 columnar indexes, and a painless upgrade path when you need more room. If you have a wide table full of sensor data and aggregation queries that take minutes, a one-line `CREATE INDEX ... USING COLUMNAR` might bring them down to about a second. Just test it on your own data first.
