# GridDB Cloud v3.3: Free Plan on Azure Marketplace, GridDB 6.0, and Columnar Indexes

GridDB Cloud v3.3 is out, and it brings a few changes worth walking through. The Free plan now lives on the Azure Marketplace with no time limit, and the database engine underneath has been upgraded to GridDB 6.0 (Enterprise Edition only for now), which adds a new columnar index type for analytical queries. You can also now carry over your Free plan to a Pay-As-You-Go like a demo game save -- cool!

In this post, we will sign up for the new Free plan, go over a few first-time setup gotchas, connect with both the Web API and the native Java client, test columnar indexes on real IoT data, and finally upgrade from Free to Pay-As-You-Go.

## Signing Up for the Free Plan

Previously, you signed up for the GridDB Cloud Free plan directly through Toshiba. With v3.3, signup goes through the Azure Marketplace like the paid plans, which you can find here: [https://marketplace.microsoft.com/en-us/product/2812187.griddb_cloud_payasyougo?tab=PlansAndPrice](https://marketplace.microsoft.com/en-us/product/2812187.griddb_cloud_payasyougo?tab=PlansAndPrice). Once Azure finishes provisioning, click **Open SaaS Account on publisher's site** to finish setting up your account.

![Free and Pay-As-You-Go plans in the Azure Marketplace](images/01-free-plan-options.png)

Here is what the Free plan gives you:

- Shared vCPU and RAM
- Up to 10 GB of storage
- Up to 3,000 DB requests per 10 minutes
- No predetermined expiration date

Note: there is no option to migrate data from another instance during Free plan signup. If you are coming from an older GridDB Cloud Free instance, plan on moving your data yourself (the GridDB Cloud CLI is handy for this).

## First-Time Setup Gotchas

Before connecting anything, you need to whitelist your IP address and create a database user.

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

With setup done, let's make sure we can actually connect and use the database.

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
# I was on cachyOS when I ran this, so I used bsdtar.
# if you are on ubuntu, you will likely use rpm2cpio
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

### Test 1: A Small, Narrow Table

For data, I used the [Environmental Sensor Telemetry](https://www.kaggle.com/) dataset from Kaggle, ingested with the CLI tool into a time series container named `kaggle`. It has 9 columns (`ts`, `device`, `co`, `humidity`, `light`, `lpg`, `motion`, `smoke`, `temp`) and 329,314 rows.

![Schema of the kaggle container](images/07-kaggle-schema.png)

The test query aggregates 4 of the 9 columns:

```sql
SELECT device, AVG(temp), AVG(humidity), MAX(co), COUNT(*) FROM kaggle GROUP BY device;
```

To get server-side numbers without the Web API round trip, I ran it with `EXPLAIN ANALYZE` in the portal's query editor, once without the index and once with it. Here are the numbers from the scan step of the profile:

| | No index | Columnar index |
|---|---|---|
| Scan type | `SCAN_CONTAINER_FULL` | `SCAN_CONTAINER_COLUMN` |
| dataStoreAccess | 42,467,328 | 2,818,048 |
| memoryUse | 1,241,656 | 42,514,992 |
| Scan time | 28 ms | 41 ms |

![EXPLAIN ANALYZE output in the query editor](images/11-explain-analyze-profile.png)

The profile confirms the index was used (`SCAN_CONTAINER_COLUMN`, with `idx_col` listed under `columnar`), and it read about 15x less data. And yet, the query was slower. At this size, the whole table already sits comfortably in memory, so reading less data barely saves anything, while the columnar scan uses far more working memory to do its job.

### Test 2: A Large, Wide Table

To give the columnar index a fair shot, we need a table that plays to its strengths: lots of columns, lots of rows, and a query that only touches a few of them. Rather than pushing millions of rows over the network, we can build it on the server with SQL.

First, a table with 50 `DOUBLE` columns:

```sql
CREATE TABLE wide (ts TIMESTAMP PRIMARY KEY, device STRING, c01 DOUBLE, c02 DOUBLE, ..., c50 DOUBLE) USING TIMESERIES;
```

Then fill it from the Kaggle data, computing each column from one of the real sensor readings:

```sql
INSERT INTO wide SELECT ts, device, temp * 1.01 + 1, humidity * 1.02 + 2, co * 1.03 + 3, ... FROM kaggle;
```

And finally, double it a few times, shifting the timestamps forward each round so the row keys never collide:

```sql
INSERT INTO wide SELECT TIMESTAMP_ADD(DAY, ts, 10), device, c01, c02, ..., c50 FROM wide;
INSERT INTO wide SELECT TIMESTAMP_ADD(DAY, ts, 20), device, c01, c02, ..., c50 FROM wide;
INSERT INTO wide SELECT TIMESTAMP_ADD(DAY, ts, 40), device, c01, c02, ..., c50 FROM wide;
INSERT INTO wide SELECT TIMESTAMP_ADD(DAY, ts, 80), device, c01, c02, ..., c50 FROM wide;
```

That leaves us with 5,269,024 rows across 52 columns. The last doubling alone took about 26 seconds.

![The final doubling INSERT adding 2,634,512 rows](images/12-wide-doubling-insert.png)
 The test query reads just 2 of the 50 data columns:

```sql
SELECT device, AVG(c07), MAX(c33), COUNT(*) FROM wide GROUP BY device;
```

And the index:

```sql
CREATE INDEX idx_wide ON wide USING COLUMNAR (device, c07, c33);
```

Here are the results:

| | No index | Columnar index |
|---|---|---|
| Scan type | `SCAN_CONTAINER_FULL` | `SCAN_CONTAINER_COLUMN` |
| dataStoreAccess | 3,016,556,544 | 37,158,912 |
| memoryUse | 1,241,656 | 37,258,848 |
| Scan time | 606 ms | 523 ms |
| Query time (portal) | 932 ms | 779 ms |

![Wide query without the index: 932 ms](images/13-wide-query-no-index.png)

![Wide query with the columnar index: 779 ms](images/14-wide-query-columnar.png)

This time the columnar index wins. It read about 81x less data, and the query ran about 16% faster end to end. These are single runs on a shared instance, so take the exact percentages with a grain of salt, but the profile numbers line up with the timings.

It is also worth noting that the speedup is much smaller than the drop in data read. Even at 5 million rows, a lot of the work in this query is the aggregation itself, not reading from storage.

### What Does It Cost?

- **Build time:** creating `idx_wide` on 5.27 million rows took about 37 seconds. For large tables, `ASYNC` is your friend.
- **Disk:** the 3-column index raised disk usage on the 10 GB Free instance from 17.35% to 17.51%, or roughly 16 MB.

![Disk usage before the index](images/15-disk-before-index.png)

![Disk usage after the index](images/16-disk-after-index.png)

- **Memory:** queries using the index needed around 37 to 42 MB of working memory in both tests, versus about 1.2 MB for a full scan.

### Takeaways

- Columnar indexes pay off on wide tables with many rows, where queries only touch a few columns.
- On small or narrow tables, they can make queries slower.
- They are cheap on disk, but you need to create and verify them through SQL, since the portal does not show them.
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

And with that, we have covered the main changes in GridDB Cloud v3.3: a Free plan with no time limit on the Azure Marketplace, native client access on that Free plan, GridDB 6.0 columnar indexes, and a painless upgrade path when you need more room. If you have a wide table full of sensor data and a lot of aggregation queries, give columnar indexes a try and let the `EXPLAIN ANALYZE` output tell you if they are worth it.
