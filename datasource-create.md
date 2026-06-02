<!-- frontmatter description="Create a new datasource in dbvr from the command line and store it in the workspace configuration." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required option](#required-option)
- [Connection options](#connection-options)
- [Options](#options)
  - [--project](#--project)
- [Examples](#examples)
<!-- END doctoc -->


## Synopsis

```
dbvr datasource create [-hV] --driver=<driver>
                             [-p=<dbPassword>] [--project=<projectIdOrName>]
                             [-secret=<secretName>] [-sm=<secretManagerId>]
                             [-u=<dbUser>]
                             [-auth=<authParams> | --auth-property=<authParams>]...
                             [-ext=<providerParams> | --extended-property=<providerParams>]...
                             [-prop=<connectionParams> | --property=<connectionParams>]...
                             [[-net=<handlerParams> | --network-handler-param=<handlerParams>]...
                              [-net-save-pwd=<savePassword> | --network-handler-save-password=<savePassword>]]
                             [[--auth-model=<authModel>]
                              [--folder=<folder>]
                              [--name=<dataSourceName>]
                              [--save-password=<savePassword>]
                              [--url=<url> |
                               [[--host=<host>]
                                [--database=<dbName>]
                                [--server=<server>]
                                [--port=<port>]]]]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

<div></div>

> **Tip**: You can create a connection in the DBeaver UI and then use it in dbvr. Both tools use the same workspace
> format. For step-by-step instructions, see [Create connection](https://dbeaver.com/docs/dbeaver/Create-Connection/).

## Description

Create a new datasource.

The datasource definition is written to the active workspace configuration, making it available for other dbvr commands
such as [`sql`](sql), [`datasource list`](datasource-list), or [`datasource update`](datasource-update).

## Required option

```
--driver=<driver>
```

> **Important**: The `--driver` value must match a registered driver. Use [`driver list`](driver-list) to see available Driver
> IDs.

## Connection options

Use connection settings to specify which database this command runs against.

Connect in one of these ways:

- use an existing datasource with `-ds` or `--datasource`
- provide a full connection specification with `-con`, `-ds-spec`, `-connect`, or `--datasource-specification`
- define a connection inline with `--driver` and connection parameters

Include credentials, network handlers, and driver-specific properties if required.

> For details on all connection settings, see [Connection options](Connection-Options).

## Options

### --project

```
--project=<projectIdOrName>
```

Store the datasource in the specified project. If not set, the datasource is created in the `General` project.

> **Tip**: Run [`project list`](project-list) to see available projects.

## Examples

Create a basic PostgreSQL datasource:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --name=pg-local \
  --host=localhost \
  --port=5432 \
  --database=testdb \
  --user=app \
  --password=secret
```

Create a datasource in a specific project and folder:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --name=pg-prod \
  --project=Prod \
  --folder=Finance \
  --host=prod-db \
  --database=maindb \
  --user=app \
  --password=secret
```

Create a datasource using a full JDBC URL:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --name=pg-url \
  --url=jdbc:postgresql://localhost:5432/testdb \
  --user=app \
  --password=secret
```

Create a datasource with an SSH tunnel:

```
dbvr datasource create \
  --driver=postgres-jdbc \
  --name=pg-ssh \
  --host=remote-db \
  --database=testdb \
  --user=app \
  --password=secret \
  -net=ssh.host=example.com \
  -net=ssh.port=22 \
  -net=ssh.user=sshuser \
  -net=ssh.authType=password \
  -net=ssh.password=sshpass
```