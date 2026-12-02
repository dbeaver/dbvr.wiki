<!-- frontmatter description="Manage cloud configurations in dbvr from the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->

`cloud` - manage cloud configurations in dbvr.

## Synopsis

```
dbvr cloud [-hV] [--debug-logs] [-license <licensePath>] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Work with cloud configurations in the current workspace.

> **Tip**: For information on configuring and using cloud providers,
> see [Configure cloud providers](Configure-Cloud-Providers).

## Commands

- [`list`](cloud-list)

    List all configured clouds in the current workspace.

- [`test`](cloud-test)

    Test connectivity to a configured cloud.