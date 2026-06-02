<!-- frontmatter description="List databases and get database DDL in dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`meta database` - database (catalog) operations in dbvr.

## Synopsis

```
dbvr meta database [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

List databases (catalogs) in a connected datasource and get their DDL statements.

## Commands

- [`list`](meta-database-list)

    List databases available in the connected datasource.

- [`ddl`](meta-database-ddl)

    Get the DDL statement for a database.