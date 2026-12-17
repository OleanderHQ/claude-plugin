# [`oleander`](https://oleander.dev/) Claude Plugin

Query and analyze data in the oleander warehouse from Claude Code or Claude Cowork.

## Getting started

1. **Install the plugin** in Claude Code:

   ```shell
   /plugin marketplace add anthropics/claude-plugins-community
   /plugin install oleander@claude-community
   ```

2. **Sign in to oleander.** Run `/mcp`, choose `oleander`, then choose
   **Authenticate**. Your browser opens on oleander, where you sign in or create
   an account and approve the connection. The plugin needs no API key and reads
   nothing from your environment.

3. **Ask Claude about your data**, for example:

   - "Describe `oleander.default.flowers`. What columns are in the table?"
   - "Show me 10 rows from `oleander.default.flowers`"
   - "How many rows are in `oleander.default.flowers`, and what are the distinct values in each column?"
   - "Which jobs failed in the last day, and what do their logs say?"

Claude uses the oleander MCP server and plugin skills to explore your lake catalog and run SQL.

## What the tools can do

The plugin connects Claude to the hosted oleander MCP server at
`https://oleander.dev/mcp`. Its tools act on your oleander organization with the
permissions of the account you connect. Most of them only read:
catalogs, schemas, query results, runs, logs, lineage, costs, audit logs and
docs. The others make changes, listed here in plain words.

| The tools can | Which tools |
| --- | --- |
| **Change and delete data.** Run SQL that inserts, updates, deletes, merges, creates, alters, drops or truncates. Writing a result to an existing table replaces its contents unless you ask to append. Run Polars scripts, which are Python and can write to tables too. | `query_submit`, `spark_sql_submit`, `query_script_run` |
| **Create, change and drop tables.** Create namespaces and tables, add, rename and drop columns, and drop whole tables. | `catalogs_namespaces_create`, `catalogs_tables_create`, `catalogs_tables_drop`, `catalogs_columns_add`, `catalogs_columns_rename`, `catalogs_columns_drop` |
| **Upload and import data into oleander.** Upload local files, send records, upload Spark code, and copy tables from databases you have connected. | `catalogs_files_stage`, `catalogs_tables_load`, `streams_ingestion_create`, `streams_records_send`, `spark_artifacts_upload`, `postgres_tables_import`, `mysql_tables_import`, `bigquery_tables_import`, `mongo_collections_import` |
| **Send data out of oleander.** Register webhooks, and send query rows, run results and notebook results to Slack channels, webhooks and email to members of your organization. Alerts and scheduled notebooks keep sending until you pause or delete them. | `webhooks_create`, `streams_alerts_create`, `streams_alerts_update`, `notebooks_apply`, `notebooks_publish`, `notebooks_run` |
| **Publish notebooks.** Create and edit notebooks, publish drafts, restore old versions, run and backfill them, and cancel runs. | `notebooks_apply`, `notebooks_cells_patch`, `notebooks_cells_run`, `notebooks_publish`, `notebooks_versions_restore`, `notebooks_run`, `notebooks_backfill`, `notebooks_runs_cancel` |
| **Start work that costs money.** Start queries, Spark jobs, table maintenance and live queries, once or on a schedule. They use compute that is billed to your oleander account, and so do notebook runs. Schedules and live queries keep billing until you pause, stop or delete them. | `query_run`, `query_script_run`, `query_submit`, `spark_sql_submit`, `spark_jobs_submit`, `maintenance_runs_submit`, `maintenance_recommendations_apply`, `maintenance_schedules_create`, `maintenance_schedules_update`, `saved_queries_schedules_create`, `saved_queries_schedules_update`, `streams_queries_create` |
| **Save and edit saved queries.** Editing a scheduled query changes what its next run does. | `saved_queries_create`, `saved_queries_update` |
| **Delete or stop other things.** Delete notebooks with their run history and result tables, and delete schedules, alerts and webhooks. Stop Spark jobs and live queries. Choose which tables Streams watches. | `notebooks_delete`, `saved_queries_schedules_delete`, `maintenance_schedules_delete`, `streams_alerts_delete`, `webhooks_delete`, `spark_jobs_abort`, `streams_queries_stop`, `streams_add`, `streams_remove` |

**Access and payments.** No tool adds or removes people, roles or permissions,
and no tool makes a payment or changes your plan. Scheduled queries and table
maintenance run as you, or as an application you choose and are allowed to manage.

**Confirmation.** Dropping tables or columns, deleting notebooks, schedules,
alerts and webhooks, and stopping Spark jobs need an explicit `confirm`
argument, and in clients that support it the server also asks you directly first.
Claude also follows the tool permission settings of the app you use it in.

To limit what Claude can do, connect an account whose role is limited.

## Local testing

### Install from this marketplace

```shell
/plugin marketplace add OleanderHQ/claude-plugin
/plugin install oleander@oleander
```

### Claude Code (`--plugin-dir`)

Load this repository directly while developing:

```bash
claude --plugin-dir .
```

> [!TIP]
> Use `/reload-plugins` to pick up changes without restarting.

### Claude Cowork

Zip this repository:

```bash
zip -r oleander.zip .
```

In the Claude desktop app, open **Customize** → **Add plugin** → **Upload plugin** and select `oleander.zip`.

After each change, re-run the zip command and upload the new file to pick up updates.

## Configuration

The MCP connection is defined in [`.mcp.json`](.mcp.json). It holds the server's
address and nothing else. You sign in through your browser, and Claude keeps the
access token.

Where no browser is available, such as CI, add the server yourself with an API
key from your account settings instead of installing the plugin:

```bash
claude mcp add --transport http oleander https://oleander.dev/mcp \
  --header "Authorization: Bearer $OLEANDER_API_KEY"
```

## Privacy and support

oleander receives the tool calls Claude makes, including the SQL it runs, and
keeps query history and audit logs for your organization. It isn't sent the rest
of your conversation.

- Documentation: <https://docs.oleander.dev>
- Privacy policy: <https://oleander.dev/privacy>
- Support: <https://oleander.dev/support> or support@oleander.dev
