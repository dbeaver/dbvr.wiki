<!-- frontmatter description="Set up dbvr to work with DBeaver. Share workspace between the DBeaver and dbvr without duplicating your setup." keywords="dbvr dbeaver integration, shared workspace" -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [How it works](#how-it-works)
- [What is shared](#what-is-shared)
- [Workflow: create in DBeaver, run with dbvr](#workflow--create-in-dbeaver-run-with-dbvr)
<!-- END doctoc -->


If you already use DBeaver, use it to configure connections and projects, and run them with dbvr. Both tools share the
same workspace, so everything you create in DBeaver is immediately available in dbvr - no extra setup.

Use this setup when you manage connections in a GUI, but run automation through CLI - for scripts, pipelines, or
scheduled jobs.

## How it works

dbvr and DBeaver read from the same `DBeaverData` directory. If both point to the same location, they share all
configuration automatically.

## What is shared

| Shared           | Description                                                          | Configure in DBeaver                                                       | Configure in dbvr                           |
|------------------|----------------------------------------------------------------------|----------------------------------------------------------------------------|---------------------------------------------|
| Workspace        | Both tools read from the same `DBeaverData` directory                | [Workspace location](https://dbeaver.com/docs/dbeaver/Workspace-Location/) | [Workspace location](Workspace-Location) |
| Connections      | All connections from `data-sources.json` are available in both tools | [Create connection](https://dbeaver.com/docs/dbeaver/Create-Connection/)   | [`datasource`](datasource)               |
| Projects         | Projects are shared between tools                                    | [Projects](https://dbeaver.com/docs/dbeaver/Projects/)                     | [`project`](project)                     |
| Drivers          | Reuse the same driver binaries                                       | [Manage drivers](https://dbeaver.com/docs/dbeaver/Driver-Manager/)         | [Driver management](Driver-Management)   |
| Network settings | SSH tunnels, proxies, and other network handlers work the same way   | [Network profiles](https://dbeaver.com/docs/dbeaver/Network-profiles//)    | [`network handlers`](network-handlers)   |

> **Tip**: If DBeaver uses a different workspace, point dbvr to it with the `-data`
> flag. [Learn more](Reference#global-options)

## Workflow: create in DBeaver, run with dbvr

1. Open DBeaver and create a connection.

    > For step-by-step instructions, see [Create connection](https://dbeaver.com/docs/dbeaver/Create-Connection/).

2. Test the connection in DBeaver to confirm it works.
3. Confirm the connection is available in dbvr and get its datasource ID:

    ```bash
    dbvr datasource list
    ```
   
    Alternatively:

    - Open the [`data-sources.json`](Configuration-Files) - the datasource ID is the top-level key
    - In DBeaver: **Edit connection -> Connection settings -> Internal parameters -> Connection ID**

4. Use the connection in dbvr by datasource ID or name:

    ```bash
    dbvr sql --datasource=my-postgres-db -in=./path/to/your.sql
    ```

    > For information on running SQL with dbvr, see [`sql`](sql).

The connection is immediately available in dbvr - no additional setup.