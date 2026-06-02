<!-- frontmatter description="Get DDL for a schema in dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Connection options](#connection-options)
- [Options](#options)
  - [--database-name](#--database-name)
  - [--schema-name](#--schema-name)
  - [--full](#--full)
  - [--project](#--project)
- [Example](#example)
<!-- END doctoc -->


`meta schema ddl` - get the DDL statement for a schema in dbvr.

## Synopsis

```
dbvr meta schema ddl [-hV]
                     [-db=<databaseName>]
                     [--full]
                     [-p=<dbPassword>]
                     [--project=<projectIdOrName>]
                     -sn=<schemaName>
                     [-u=<dbUser>]
                     [-auth=<authParams>]...
                     [-ext=<providerParams>]...
                     [-prop=<connectionParams>]...
                     [[-net=<handlerParams>]...
                      [-net-save-pwd=<savePassword>]]
                     (-ds=<existDataSourceIdOrName> |
                      -con=<connectionSpec> |
                      [--driver=<driver>
                        [[--auth-model=<authModel>]
                         [--folder=<folder>]
                         [--name=<dataSourceName>]
                         [--save-password=<savePassword>]
                         [--url=<url> |
                          [[--host=<host>]
                           [--database=<dbName>]
                           [--server=<server>]
                           [--port=<port>]]]]])
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Get the DDL statement for a schema.

## Connection options

Use connection settings to specify which database this command runs against.

Connect in one of these ways:

- use an existing datasource with `-ds` or `--datasource`
- provide a full connection specification with `-con`, `-ds-spec`, `-connect`, or `--datasource-specification`
- define a connection inline with `--driver` and connection parameters

Include credentials, network handlers, and driver-specific properties if required.

> For details on all connection settings, see [Connection options](Connection-Options).

## Options

### --database-name

```
-db, --database-name=<databaseName>
```

Database (catalog) that contains the schema.

### --schema-name

```
-sn, --schema-name=<schemaName>
```

Schema to retrieve the DDL for.

### --full

```
--full
```

Include extended properties in the DDL output.

### --project

```
--project=<projectIdOrName>
```

Use a datasource from the specified project.

> **Tip**: Run [`project list`](project-list) to see available projects.

## Example

```
dbvr meta schema ddl -ds=pg-local -db=testdb -sn=public
```

Sample output:

```sql
-- DROP SCHEMA public;

CREATE SCHEMA public AUTHORIZATION admin;
```