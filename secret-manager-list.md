<!-- frontmatter description="List all secret manager configurations defined in dbvr." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Example](#example)
<!-- END doctoc -->

## Synopsis

```
dbvr secret-manager list [-hV]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Print all configured secret managers.

The output includes configuration IDs and names. Use these values with other commands such as [`update`](secret-manager-update), [`delete`](secret-manager-delete), or [`view`](secret-manager-view).

## Example

```
dbvr secret-manager list
```

Sample output:

```
ID                                     NAME                  TYPE            DESCRIPTION
4a520268-52eb-4af1-a6c5-9c843f8fa3a8   CyberArk Production   CyberArk        Production secrets storage
5597f31c-f148-4c87-a2dd-0ab65b81e947   Vault Production      Vault secrets   HashiCorp Vault for prod environment
```

The table includes:

- `ID` - configuration identifier
- `NAME` - configuration name
- `TYPE` - secret manager type
- `DESCRIPTION` - optional description