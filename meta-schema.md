<!-- frontmatter description="List schemas and get schema DDL in dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->


`meta schema` - schema operations in dbvr.

## Synopsis

```
dbvr meta schema [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

List schemas in a connected datasource and get their DDL statements.

## Commands

- [`list`](meta-schema-list)

    List schemas in the connected datasource.

- [`ddl`](meta-schema-ddl)

    Get the DDL statement for a schema.