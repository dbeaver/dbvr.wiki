<!-- frontmatter description="Inspect database metadata in dbvr from the command line - list databases, schemas, tables, and get DDL." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`meta` - inspect database metadata in dbvr.

## Synopsis

```
dbvr meta [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Browse the object hierarchy of a connected database and retrieve DDL statements for databases, schemas, and tables.

## Commands

- [`database`](meta-database)

    List databases (catalogs) and get their DDL.

- [`schema`](meta-schema)

    List schemas and get their DDL.

- [`table`](meta-table)

    List tables and get their DDL.