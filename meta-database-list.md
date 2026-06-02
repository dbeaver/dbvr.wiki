<!-- frontmatter description="List databases available in a connected datasource using dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Connection options](#connection-options)
- [Options](#options)
  - [--database-name](#--database-name)
  - [--project](#--project)
- [Example](#example)
<!-- END doctoc -->


`meta database list` - list databases available in a connected datasource.

## Synopsis

```
dbvr meta database list [-hV]
                        [-db=<databaseName>]
                        [-p=<dbPassword>]
                        [--project=<projectIdOrName>]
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

List databases (catalogs) available in a connected datasource.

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

Filter the output by database (catalog) name.

### --project

```
--project=<projectIdOrName>
```

Use a datasource from the specified project.

> **Tip**: Run [`project list`](project-list) to see available projects.

## Example

```
dbvr meta database list -ds=pg-local
```

Sample output:

```
postgres
template0
template1
testdb
```

List databases using inline connection parameters:

```
dbvr meta database list \
  --driver=postgres-jdbc \
  --host=localhost \
  --port=5432 \
  -u=admin \
  -p=password
```