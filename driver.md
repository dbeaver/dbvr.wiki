<!-- frontmatter description="Work with database drivers in dbvr from the command line - list supported drivers." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`driver` - work with database drivers in dbvr.

## Synopsis

```
dbvr driver [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Manage database drivers available in dbvr.

Drivers define how dbvr connects to specific database engines. Some drivers are bundled with the application, while
others can be downloaded automatically when first used.

> Driver IDs returned by this command are used in [`datasource create`](datasource-create), [`sql`](sql), and 
> [`auth-models`](auth-models).

<div></div>

> **Tip**: Driver management in dbvr follows the same model as in DBeaver. For details on driver configuration, download
> sources, and versions, see [Driver manager](https://dbeaver.com/docs/dbeaver/Driver-Manager/).

## Commands

- [`list`](driver-list)

    Show the list of supported database drivers.