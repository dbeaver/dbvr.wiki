<!-- frontmatter description="List all product licenses imported into the dbvr workspace from the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Example](#example)
<!-- END doctoc -->

`list-license` - list all product licenses imported into the dbvr workspace.

## Synopsis

```
dbvr list-license [-hV]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Show all product licenses stored in the current workspace.

## Example

```
dbvr list-license
```

Sample output:

```
ID                 Type          Owner             End Date
CL-1Z1MVZNG-Z4BY   PER_MACHINE   John Smith        Thu Feb 04 14:41:26 CET 2027
```

The output includes:

| Column   | Description                   |
|----------|-------------------------------|
| ID       | License identifier            |
| Type     | License type                  |
| Owner    | Name the license is issued to |
| End Date | License expiration date       |