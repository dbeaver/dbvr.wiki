<!-- frontmatter description="Reference documentation for dbvr CLI commands." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Global options](#global-options)
- [Commands](#commands)
  - [SQL](#sql)
  - [Shell completion](#shell-completion)
  - [Licensing](#licensing)
  - [Metadata](#metadata)
  - [Projects](#projects)
  - [Cloud](#cloud)
  - [Drivers](#drivers)
  - [Secret managers](#secret-managers)
  - [Datasources](#datasources)
  - [MCP](#mcp)
  - [Authentication and network](#authentication-and-network)
- [Exit codes](#exit-codes)
<!-- END doctoc -->


`dbvr` - command line interface for database access and automation.

> **Quick reference**:
>
> - [Cheat sheet](Cheat-Sheet)
> - [List of all commands](#commands)

## Synopsis

```
dbvr [-hV] [--debug-logs] [--stateless] [-data <path>] [-license <path>] [COMMAND]
```

## Description

`dbvr` is the main entry point for all command line operations, including connection management, driver configuration,
and SQL execution.

## Global options

- `-h`, `-help`, `--help`

    Show the help message and exit

- `-v`, `-V`, `--version` 

    Print the dbvr version and exit

- `--debug-logs` 

    Enable debug logging. Logs are printed to the console

- `-data <path>`

    Specify the workspace directory for the current command. For information on workspace paths, see
    [Workspace location](Workspace-Location#select-a-workspace).

- `-license <path>`, `license <path>`

    Use an external license file for the current command - useful in portable or containerized environments.

    The license file must contain the full license text exactly as received after purchase. [Learn more](License-Management)

    For information on using `DBVR_LICENSE_CUSTOM_PATH` instead, see
    [Use an environment variable](License-Management#use-an-environment-variable).

    > **Important**: The license is **not imported** into the workspace and is **not stored** permanently. It is
    > applied only for the current process.

- `--stateless`

    Run in stateless mode. Disables functionality that depends on persistent state storage:

    - Query history is not recorded (QMDB database is not used).
    - Driver updates are not downloaded automatically in the background.

    Use this flag in temporary or read-only environments, such as containers or CI pipelines, where dbvr shouldn’t write
    state to disk.

## Commands

### SQL

Run queries and scripts.

- [`sql`](sql)

### Shell completion

Generate shell completion scripts.

- [`completion`](completion)

### Licensing

Manage product licenses.

- [`import-license`](import-license)
- [`list-license`](list-license)
- [`delete-license`](delete-license)

### Metadata  
  
Browse database object hierarchy and retrieve DDL.  
  
- [`meta`](meta)  
  
  - [`meta database`](meta-database)  
  
      - [`meta database list`](meta-database-list)  
      - [`meta database ddl`](meta-database-ddl)  
  
  - [`meta schema`](meta-schema)  
  
      - [`meta schema list`](meta-schema-list)  
      - [`meta schema ddl`](meta-schema-ddl)  
  
  - [`meta table`](meta-table)  
  
      - [`meta table list`](meta-table-list)  
      - [`meta table ddl`](meta-table-ddl)

### Projects

Organize datasources inside a workspace.

- [`project`](project)

    - [`project list`](project-list)
    - [`project create`](project-create)
    - [`project rename`](project-rename)
    - [`project delete`](project-delete)
    - [`project default`](project-default)

### Cloud

> **Note**: This feature is not available in dbvr Community.

Manage cloud providers.

- [`cloud`](cloud)

    - [`cloud list`](cloud-list)
    - [`cloud test`](cloud-test)

### Drivers

Inspect supported database drivers.

- [`driver`](driver)

    - [`driver list`](driver-list)

### Secret managers

> **Note**: This feature is not available in dbvr Community.

Connect to external secrets services to retrieve credentials at runtime.

- [`secret-manager`](secret-manager)

    - [`secret-manager create`](secret-manager-create)
    - [`secret-manager update`](secret-manager-update)
    - [`secret-manager delete`](secret-manager-delete)
    - [`secret-manager list`](secret-manager-list)
    - [`secret-manager view`](secret-manager-view)

### Datasources

Create and manage connection definitions.

- [`datasource`](datasource)

    - [`datasource create`](datasource-create)
    - [`datasource update`](datasource-update)
    - [`datasource delete`](datasource-delete)
    - [`datasource list`](datasource-list)
    - [`datasource view`](datasource-view)
    - [`datasource move`](datasource-move)

### MCP

> **Note**: This feature is not available in dbvr Community.

Expose a database connection to AI tools via the Model Context Protocol (MCP).

- [`mcp`](mcp)

    - [`mcp start`](mcp-start)
    - [`mcp configuration`](mcp-configuration)

### Authentication and network

Inspect authentication models and network handlers.

- [`auth-models`](auth-models)
- [`network-handlers`](network-handlers)

## Exit codes

`dbvr` returns a process exit code after execution.
Use it in scripts and CI pipelines to detect success or failure.

- `0` - command completed successfully
- `1` - execution error, such as invalid arguments, connection failure, or SQL error
- `2` - command usage error, such as missing required parameters or incorrect syntax

Non-zero exit codes indicate that the operation did not complete successfully.