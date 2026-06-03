<!-- frontmatter description="Use dbvr as an MCP server to give AI tools direct access to your databases." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->

`mcp` - expose a database connection as an MCP server.

## Synopsis

```
dbvr mcp [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

The `mcp` command starts an MCP (Model Context Protocol) server that connects to a database and exposes it to AI tools
via the [Model Context Protocol](https://modelcontextprotocol.io).

The server lets the AI explore your database structure and run queries. See [`mcp start`](mcp-start) for the full
list of available tools.

## Commands

- [`start`](mcp-start)

    Start an MCP server for a datasource. The server runs in the foreground and communicates over stdio.

- [`configuration`](mcp-configuration)

    Print a configuration snippet you can paste into your AI tool's MCP config file.