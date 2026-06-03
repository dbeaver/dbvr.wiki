<!-- frontmatter description="Delete a secret manager configuration from dbvr using the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required argument](#required-argument)
- [Example](#example)
<!-- END doctoc -->

## Synopsis

```
dbvr secret-manager delete [-hV] <configurationId>
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Remove the secret manager configuration from the workspace.

## Required argument

```
<configurationId>
```

Specify the secret manager configuration ID to delete.

> **Tip**: Run [`secret-manager list`](secret-manager-list) to see available configurations and their IDs.

## Example

```
dbvr secret-manager delete aws-prod
```