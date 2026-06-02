<!-- frontmatter description="Manage dbvr datasources from the command line - create, update, delete, list, and view connections." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`datasource` - manage database connections in dbvr.

## Synopsis

```
dbvr datasource [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Manage connection definitions stored in the current workspace.

A datasource is a database connection configuration persisted in `data-sources.json`. It defines how dbvr connects to a
database - driver, host, port, credentials, authentication model, and optional network settings such as SSH or proxy.

Datasources let you:

- reuse connection settings across commands like [`sql`](sql) and [`meta
- separate connections by project, for example production, staging, or development
- maintain multiple configurations for the same database

You can create, update, view, list, move, or delete datasources from the command line.

## Commands

- [`create`](datasource-create)

    Create a new datasource and store it in the workspace configuration.

- [`update`](datasource-update)

    Update properties of an existing datasource.

- [`delete`](datasource-delete)

    Delete a datasource from the workspace.

- [`list`](datasource-list)

    List all datasources available in the current workspace.

- [`move`](datasource-move)

    Move a datasource to a different project or folder.

- [`view`](datasource-view)

    View full datasource configuration in JSON format.