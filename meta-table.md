<!-- frontmatter description="List tables and get table DDL in dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`meta table` - table operations in dbvr.

## Synopsis

```
dbvr meta table [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

List tables in a connected datasource and get their DDL statements.

## Commands

- [`list`](meta-table-list)

    List tables in the connected datasource.

- [`ddl`](meta-table-ddl)

    Get the DDL statement for a table.