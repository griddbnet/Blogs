# Using the GridDB MCP Server with GridDB Cloud

## Introduction

In this article, we will be connecting the brand new official GridDB MCP server to a GridDB Cloud instance so that an AI agent can query your data directly. This is actually our third go at putting an LLM in front of GridDB. We previously used Azure AI Foundry to analyze GridDB Cloud data pulled via the Web API, and after that we got GridDB working inside of Chat2DB with a local model.
This time around, the model can explore the schema, write its own SQL, run it against GridDB Cloud, and read back the results, all from inside of VS Code or Claude Code. We will go over the setup (which has a couple of quirks for GridDB Cloud), run some queries, look at where the model trips up on GridDB's SQL dialect, and then fix that with a small agent skill.

## What is MCP?

MCP (Model Context Protocol) is an open standard for giving AI agents tools to use. An MCP server runs on your machine and advertises a list of tools, and any MCP client (VS Code with Copilot, Claude Code, Claude Desktop, Cursor, etc) can launch it and let its model call those tools. The model never writes any connection code itself; it just picks a tool, fills in the arguments, and reads what comes back.

The [GridDB MCP server](https://github.com/griddb/mcp_server) is a small Python program that talks to GridDB through the JDBC driver. Out of the box, it gives the model three read-only tools:

- `list_tables`: lists every table in the database
- `describe_table`: returns a table's columns and their types
- `read_query`: runs a `SELECT` statement and returns the rows

There is also an `optional/server.py` which adds `write_query` and `create_table`.

NOTE: once you swap in the optional server, the agent can change and delete your data. I would keep that one far away from anything you care about.

So when you ask something like "which hour had the highest CO reading?", the model writes the SQL, the server runs it against GridDB Cloud, and the model explains the rows it gets back. Pretty cool!

## Prereqs

To follow along, you will need:

1. A GridDB Cloud instance, with a database user and your IP address added to the allowlist in the portal
2. Python 3.12 and [uv](https://docs.astral.sh/uv/)
3. A JDK (the server starts up a JVM to load the JDBC driver)
4. VS Code with GitHub Copilot, or Claude Code (or both!)

## Setting Up the MCP Server for GridDB Cloud

First, clone the repo and install its dependencies:

```bash
git clone https://github.com/griddb/mcp_server
cd mcp_server
uv sync --frozen --no-dev
```

If you were connecting to a local GridDB CE instance, the README would have you grab the JDBC driver from Maven and you'd be off to the races. GridDB Cloud needs a little more work.

### Grabbing the GridDB Cloud JDBC Jars

To connect to GridDB Cloud, the Maven jar alone won't cut it. You will need three jars from the GridDB Cloud download: `gridstore.jar`, `gridstore-jdbc.jar` (the Cloud version), and `gridstore-advanced.jar`. Copy all three into the root of the `mcp_server` folder.

You can download from the GridDB Cloud support page.

The server hardcodes a single jar onto the JVM's classpath, so we need to change one line in `src/mcp_server_griddb/server.py`:

```python
jpype.startJVM(classpath=["./gridstore.jar", "./gridstore-jdbc.jar", "./gridstore-advanced.jar"])
```

Those paths are relative, which means the server needs to be started from inside of the `mcp_server` folder. Keep that in mind for the client configs below.

### The Connection URL

GridDB Cloud connects over its public route, and the JDBC URL looks like this:

```text
jdbc:gs:///<cluster name>/<database>?notificationProvider=<URL-encoded provider URL>&sslMode=PREFERRED&connectionRoute=PUBLIC
```

You can find your cluster name and notification provider URL in the GridDB Cloud portal. The provider URL needs to be URL-encoded, and the user and password are your GridDB Cloud database user's.

NOTE: the notification provider URL has a signature baked into it, so treat it like a password and don't commit it anywhere.

### VS Code (GitHub Copilot)

For VS Code, add the server to your `mcp.json`:

```json
{
  "servers": {
    "griddb": {
      "command": "uv",
      "args": ["run", "mcp-server-griddb",
               "--url", "<your Cloud JDBC URL>",
               "--user", "<db user>", "--password", "<db password>"],
      "cwd": "/home/you/mcp_server",
      "env": { "JAVA_HOME": "/path/to/your/jdk" }
    }
  }
}
```

The `cwd` is what takes care of those relative jar paths. The `JAVA_HOME` is there because VS Code doesn't necessarily inherit your shell's environment, and without Java the server just fails quietly. When that happened to me, Copilot actually noticed the tool was broken and started writing its own Python scripts in the terminal to query the database instead. Impressive, but not MCP at all!

![Copilot writing its own MCP client in Python after the server failed to start](images/python-workaround.png)

Once that's saved, open up Copilot Chat, switch it to **Agent** mode, and the griddb tools will show up under the tools icon next to the model picker.

![Copilot Chat in Agent mode](images/copilot-agent.png)

NOTE: I first tried this on the free tier of GitHub Copilot, and the chat kept crashing with errors. We confirmed this isn't a GridDB or MCP server problem; it's a limitation of the Copilot Free plan. If you run into the same thing, switch to a paid model. I used Claude Code with a paid Claude plan and had no issues.

### Claude Code

For Claude Code, it's just one command, run from inside of the `mcp_server` folder:

```bash
claude mcp add griddb -- uv --directory . run mcp-server-griddb \
  --url '<your Cloud JDBC URL>' --user '<db user>' --password '<db password>'
```

Small note, make sure to wrap the URL in quotes since it has `&` characters in it. Then start `claude` in that same folder and run `/mcp` to confirm the server is connected.

![The griddb server's list_tables tool in Claude Code's /mcp menu](images/claude-code-mcp.png)

## Querying GridDB Cloud

Now for the fun part. Let's ask some questions about the data and see how it does.

First up, a couple of questions about our CPU metrics and air quality tables:

> What's the hourly average of cpuMetrics over the last day of data? Any spikes? Which aqdata readings were worst for air quality, and when?

![Answer about cpuMetrics and aqdata](images/cpu-aq-answer.png)

Not bad! It even pointed out that the CPU table only had 25 samples, all within the same hour, so the "hourly average" was really just a partial hour. Next, let's try something a little more involved on our IoT `device` table:

> Find any readings where CO or smoke spiked well above normal. When did they happen and how long did they last? Are there gaps in the data, periods where the sensor stopped reporting?

![Answer about CO and smoke spikes and reporting gaps](images/spike-answer.png)

Cool! It picked a reasonable outlier rule (anything more than two standard deviations above the average), found the cluster of spikes on July 12, and figured out the sensor reports about every 28 minutes with no real gaps.

One tip: you can expand any of the tool calls in the chat to see the exact SQL the model sent to GridDB Cloud. That is the easiest way to double check that it isn't just making the numbers up.

![The expanded steps, showing the read_query calls](images/spike-steps.png)

## Where Things Go Wrong: GridDB's SQL Dialect

Simple questions worked great, but time-bucketed questions are where the model started to struggle. The model knows generic SQL really well, but it doesn't know GridDB's flavor of SQL, so it guesses. Here's the question I asked:

> Using only the griddb tools (no terminal), give me the hourly average CO and smoke for July 12, and flag any hour more than double the overall average.

The "no terminal" part is there because, without it, Copilot would happily pull every single row and do the math itself in Python scripts. The answer was right, but GridDB was just being used as a glorified row fetcher.

![Copilot asking to run a Python script in the terminal](images/run-in-terminal.png)

With the restriction in place, the model's first few attempts all failed because it was writing SQL from other databases:

- `EXTRACT(HOUR FROM ts)` is Postgres syntax. GridDB uses `EXTRACT(HOUR, ts)`
- `HOUR(ts)` is MySQL. It doesn't exist in GridDB
- `TIMESTAMP('2020-07-12 00:00:00')` fails because GridDB wants the ISO format with a `T`: `TIMESTAMP('2020-07-12T00:00:00Z')`

![The failing read_query calls](images/dialect-errors.png)

It did eventually figure it out, but only by brute force: one `SELECT` per hour, glued together with `UNION ALL`, over about ten tool calls. GridDB actually has a clause built for exactly this, which the model never found:

```sql
SELECT ts, AVG(co), AVG(smoke)
FROM device
WHERE ts >= TIMESTAMP('2020-07-12T00:00:00Z')
  AND ts <  TIMESTAMP('2020-07-13T00:00:00Z')
GROUP BY RANGE(ts) EVERY(1, HOUR)
```

![The brute-forced UNION ALL query and the final answer](images/brute-force.png)

There is also a quieter issue with timezones. GridDB stores timestamps in UTC, but the MCP server hands them back converted to the local time of whatever machine it's running on, with no offset attached. In my case the model noticed that the results were off by a few hours and adjusted on its own, but this is the kind of thing that can silently give you wrong answers.

## Teaching the Model GridDB with a Skill

So how do we fix this? The obvious answer is to just paste GridDB's SQL reference into the chat and call it a day. That technically works, but the reference is over 4,000 lines long, and everything in the chat's context gets sent along with every single request to the model. You end up paying for the whole manual on every turn, and the useful bits get buried in stuff the model doesn't need.

A much nicer option is an agent skill. A skill is just a `SKILL.md` file with a name, a one-line description, and some instructions. The agent only looks at the description until a task actually matches it, and only then does it load the rest. So I put together a GridDB SQL skill of about 200 lines that only covers the things models tend to get wrong:

- Timestamps need the ISO format with a `T`, and you can't compare a timestamp against a plain string
- The GridDB versions of common functions: `EXTRACT(HOUR, ts)`, `TIMESTAMP_TRUNC(HOUR, ts)`, `TIMESTAMP_ADD(DAY, ts, -7)`, `STRFTIME`
- `GROUP BY RANGE(ts) EVERY(n, unit)` as the go-to for time buckets, along with its rules
- `GROUP BY` only takes column names or aliases, and there's no `WITH` clause
- Only one window function per `SELECT`, and no `ROWS BETWEEN`
- Ready-to-go patterns for outliers, IQR thresholds, and finding gaps in the data, all done in SQL
- `CAST(ts AS STRING)` to get timestamps back in UTC

I tested every rule against a live GridDB instance, and a couple of them surprised me. For example, the docs show `GROUP BY RANGE ts` without parentheses, but GridDB 5.9 rejects it. Another one: inside of a `GROUP BY RANGE` query, if you wrap the time column in a function, you get back some random row's timestamp instead of the start of the bucket.

To install it, drop the folder into your skills directory. Claude Code reads `~/.claude/skills/`, and VS Code's Copilot agent [reads that same folder](https://code.visualstudio.com/docs/copilot/customization/agent-skills), along with `~/.copilot/skills/` and `.github/skills/` inside of a project:

```text
~/.claude/skills/griddb-sql/SKILL.md
```

The `SKILL.md` file is included with the source code for this blog, so feel free to grab it.

## How Does This Compare to Foundry and Chat2DB?

Since this is our third attempt at this, let's take a quick look at how they all stack up. The biggest difference really comes down to who decides what data gets looked at.

With **Azure AI Foundry**, the LLM never touched GridDB at all. Our own Python script decided what data to pull through the GridDB Cloud Web API, bucketed it, and only then handed it over to the model. That means you either pull all of the data out of GridDB up front, or you hard-code the specific queries ahead of time. The model can only analyze what the script gives it, so asking a new question means going back and changing the code.

With **Chat2DB**, the model did write its own SQL, so it was already deciding what to query. But GridDB isn't supported out of the box, so we had to patch in our own driver entry, and our local model (gpt-oss:20b) confidently got the time-bucketed question wrong.

With the **MCP server**, the AI decides what data it needs. It looks up the tables, picks the columns and time ranges, writes the query, and GridDB does the filtering and aggregating, so only the results get sent back to the model. If a query fails, it reads the error and tries again. And since it's MCP, it works from whatever editor you already use.

NOTE: the model can still choose to pull every row and crunch the numbers itself (Copilot tried exactly that in the section above). That's one more reason the skill pushes it to do the math in SQL.

One thing all three have in common: whenever a model had to write GridDB SQL on its own, time bucketing is where it went wrong. That's exactly the part a skill can fix once for every client.

## Conclusion

And with that, we have an AI agent that can query GridDB Cloud straight from VS Code or Claude Code with just a few lines of config. It's a huge step up from our previous attempts, and with the skill installed, the model actually knows how to talk to GridDB instead of guessing.

If you want to try it out yourself, the MCP server can be found here: https://github.com/griddb/mcp_server. The skill is just one markdown file, so feel free to grab it and tweak it for your own tables.
