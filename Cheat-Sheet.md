<!-- frontmatter description="Quick reference cheat sheet for dbvr CLI commands, options, and common usage patterns." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Activate license](#activate-license)
  - [Import license into the workspace](#import-license-into-the-workspace)
  - [Use external license file without importing](#use-external-license-file-without-importing)
- [Organize environments with projects](#organize-environments-with-projects)
- [Configure connections](#configure-connections)
- [Execute SQL](#execute-sql)
  - [Export results](#export-results)
  - [Use cloud storage](#use-cloud-storage)
- [Use dbvr as an MCP server](#use-dbvr-as-an-mcp-server)
<!-- END doctoc -->


## Activate license

### Import license into the workspace

```
dbvr import-license -in=path/to/license.txt
```

> See [`import-license`](import-license).

### Use external license file without importing

```
dbvr -license /opt/dbvr/license.txt project list
```

> See [global options](Reference#global-options).

## Organize environments with projects

Create logical environments such as `Test` and `Prod`:

```
dbvr project create --name=Test
dbvr project create --name=Prod
```

List projects:

```
dbvr project list
```

> See:
>
> - [`project`](project)
> - [`project list`](project-list)
> - [`project create`](project-create)
> - [`project rename`](project-rename)
> - [`project delete`](project-delete)

## Configure connections

Review authentication models and network handlers before creating datasources.

List available authentication models:

```
dbvr auth-models --driver=postgres-jdbc
```

List supported network handlers:

```
dbvr network-handlers --driver=postgres-jdbc
```

> See:
>
> - [`auth-models`](auth-models)
> - [`network-handlers`](network-handlers)

Create a datasource in the `Test` project:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --project=Test \
  --name=pg-test \
  --host=test-db.internal \
  --database=appdb \
  --user=app \
  --password=secret
```

Create a datasource in the `Prod` project:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --project=Prod \
  --name=pg-prod \
  --host=prod-db.internal \
  --database=appdb \
  --user=app \
  --password=secret
```

List datasources:

```
dbvr datasource list
```

> See:
>
> - [`datasource`](datasource)
> - [`datasource create`](datasource-create)
> - [`datasource update`](datasource-update)
> - [`datasource view`](datasource-view)
> - [`datasource delete`](datasource-delete)
> - [`datasource list`](datasource-list)

## Execute SQL

Run a query using an existing PostgreSQL datasource named `pg-local` in the `General` project:

```
dbvr sql --project=General -ds=pg-local 'SELECT current_database() AS database_name;'
```

Run an existing SQL file. Replace `CONNECTION_NAME` with an existing datasource ID or name and `ABSOLUTE_FILE_PATH` with the full absolute path to your SQL file:

```
dbvr sql -ds="CONNECTION_NAME" -in="ABSOLUTE_FILE_PATH"
```

Run with inline connection:

```
dbvr sql \
  --driver=postgres-jdbc \
  --host=localhost \
  --port=5432 \
  --database=postgres \
  "SELECT id, name FROM (VALUES (101, 'John Doe'), (102, 'Maya Chen')) AS c(id, name) WHERE name = 'John Doe';"
```

> See [`sql`](sql).

### Export results

Export query results to CSV:

```
dbvr sql \
  -ds=pg-test \
  -format=csv \
  -out=path/to/users.csv \
  "select * from users;"
```

> See [`sql`](sql#-output-file).

### Use cloud storage

Write results to Azure, GCP, or S3 using cloud URIs:

```
dbvr sql -ds=pg-prod -in=gs://my-bucket/script.sql -out=gs://my-bucket/output.txt
dbvr sql -ds=pg-prod -in=s3:///my-bucket/script.sql -out=s3:///my-bucket/output.txt
dbvr sql -ds=pg-prod -out=azb:///output.txt?endpoint=https://myaccount.blob.core.windows.net "select * from orders;"
```

List and test configured clouds:

```
dbvr cloud list
dbvr cloud test azure
```

> See [`cloud`](cloud).

## Use dbvr as an MCP server

Connect an AI tool (Claude, Cursor, or any MCP-compatible client) to your database.

To start the server manually:

```
dbvr mcp start -ds=my-postgres
```

Get a configuration snippet for your AI tool:

```
dbvr mcp configuration -ds=my-postgres
```

Paste the output into your AI tool's MCP config file. This lets the tool access the datasource through dbvr MCP.

> See:
>
> - [`mcp`](mcp)
> - [`mcp start`](mcp-start)
> - [`mcp configuration`](mcp-configuration)