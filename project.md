<!-- frontmatter description="Work with projects in dbvr from the command line - create, list, rename, and delete projects." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Use a project password](#use-a-project-password)
- [Commands](#commands)
<!-- END doctoc -->


`project` - work with workspace projects in dbvr.

## Synopsis

```
dbvr project [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Work with projects in the current workspace.

Projects help you organize datasources by context - for example separate production, staging, and development
environments, or group connections by team or task.

Each datasource belongs to a project. A new workspace starts with `General` as the default project.
Without `--project`, `datasource list` and `datasource create` use the current default project.
To change it, run [`project default`](project-default).

> Projects can be referenced in commands like [`datasource create`](datasource-create),
> [`datasource list`](datasource-list), [`datasource update`](datasource-update), [`sql`](sql), and
> [`auth-models`](auth-models) using the `--project` option.

> **Tip**: Projects in dbvr use the same workspace structure as in DBeaver. For details, see [Projects](https://dbeaver.com/docs/dbeaver/Projects/).

## Use a project password

> **Note**: This feature is not available in dbvr Community.

For information on setting and using a project password in dbvr, see [Password protection](Security#protect-a-project-with-a-project-password).

## Commands

- [`list`](project-list)

    List all projects in the current workspace.

- [`create`](project-create)

    Create a new project.

- [`delete`](project-delete)

    Delete an existing project.

- [`rename`](project-rename)

    Rename an existing project.

- [`default`](project-default)

    Set the default project.