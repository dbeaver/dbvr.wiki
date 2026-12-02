<!-- frontmatter description="List projects in the current dbvr workspace from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Example output](#example-output)
<!-- END doctoc -->


## Synopsis

```
dbvr project list [-hV]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

List all projects available in the current workspace.

Use a project ID or name with `--project` to list its connections. For information on listing connections, see
[`datasource list`](datasource-list).

## Example output

```
dbvr project list
```

Sample output:

```
ID        NAME      DEFAULT   DESCRIPTION
General   General   yes                   
Test      Test                Environment for testing and QA
Prod      Prod                Production environment
```

The table includes:

- `ID` - internal project identifier
- `NAME` - project name
- `DEFAULT` - marked with `yes` if this is the default project. To change it, use [`project default`](project-default)
- `DESCRIPTION` - optional project description

To list connections in the sample `Test` project, run:

```
dbvr datasource list --project=Test
```