<!-- frontmatter description="Delete a product license from the dbvr workspace from the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required argument](#required-argument)
- [Example](#example)
<!-- END doctoc -->

`delete-license` - delete a product license from the dbvr workspace.

## Synopsis

```
dbvr delete-license [-hV] <licenseId>
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Delete a product license from the current workspace.

## Required argument

```
<licenseId>
```

ID of the license to delete.

> Use [`list-license`](list-license) to see available license IDs.

## Example

```
dbvr delete-license CL-1R1MFDNG-Z4BY
```