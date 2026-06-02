<!-- frontmatter description="Set the default project in the current dbvr workspace from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required options](#required-options)
- [Example](#example)
<!-- END doctoc -->


## Synopsis

```
dbvr project default [-hV]
                     <projectIdOrName>
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Set a project as the default for the current workspace.

Commands that work with connections and datasources - like [`datasource list`](datasource-list) or [`sql`](sql) -
use the default project when no `--project` option is specified.

To see which project is currently set as default, use [`project list`](project-list).

## Required options

```
<projectIdOrName>
```

Project ID or project name to set as default.

> Use [`project list`](project-list) to see available project names and IDs.

## Example

Set the default project:

```
dbvr project default Prod
```