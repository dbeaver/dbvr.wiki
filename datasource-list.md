<!-- frontmatter description="List datasources defined in a dbvr workspace project." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Options](#options)
  - [--project](#--project)
- [Example](#example)
<!-- END doctoc -->


## Synopsis

```
dbvr datasource list [-hV] [--project=<projectIdOrName>]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Print the datasources defined in a workspace project.

Use `NAME` to identify the connection shown in the DBeaver UI and `ID` to reference it in commands.

## Options

### --project

```
--project=<projectIdOrName>
```

List only datasources stored in the specified project. Specify its ID or name. If not set, the command lists datasources
in the current default project.

> **Tip**: Run [`project list`](project-list) to see available projects and identify the current default.

## Example

1. List the available projects:

   ```
   dbvr project list
   ```

2. List connections in the `General` project after [creating the PostgreSQL datasource](datasource-create#examples):

   ```
   dbvr datasource list --project=General
   ```

Output excerpt:

```
ID                                             NAME      DRIVER
postgres-jdbc-1a1a1afe12e-31d0f920319e6b1c        pg-docs   postgres-jdbc
```

Generated datasource IDs vary. To inspect this datasource by name, run
[`dbvr datasource view --project=General pg-docs`](datasource-view#example).

The table includes:

- `ID` - internal datasource identifier
- `NAME` - datasource name
- `DRIVER` - driver ID used by the datasource

> **Tip**: Use the datasource ID with [`meta`](meta) commands to browse databases, schemas, and tables - for example, `dbvr meta table list -ds=<ID>`.