<!-- DOCTOC SKIP -->
# About dbvr

**dbvr** is a database management CLI from DBeaver.

<div align="center"><img src="images/dbvr-head.png" width="300"/></div>

dbvr provides command-line access to a wide range of databases. It supports relational, NoSQL, and cloud databases, with
configurable drivers and authentication methods. Database connections and operations behave consistently across
environments, which makes dbvr suitable for use in scripts, servers, and automated setups.

dbvr supports common database operations used in scripts and automated workflows. These include executing SQL queries
and scripts, and importing or exporting data in standard formats. dbvr also exposes other
database functionality available through the DBeaver engine, allowing database operations to be executed without a graphical
interface.

> dbvr is available in two editions: [dbvr](https://dbeaver.com/dbvr/) and [dbvr Community](https://github.com/dbeaver/dbvr).
> The dbvr Community edition is free and open source. The dbvr edition adds support for additional databases, drivers, and
> enterprise features. dbvr-only features are marked with ![](images/commercial.png 'Available only in PRO') in the table of contents.

# Table of contents

- ## Getting started
  - [Installation](Installation)
  - [License management](License-Management)
  - [Cheat sheet](Cheat-Sheet)
- ## [Glossary](Glossary)
- ## [Reference](Reference)
- ## Commands
  - ### [import-license](import-license)
  - ### [list-license](list-license) ![](images/commercial.png 'Available only in PRO')
  - ### [delete-license](delete-license) ![](images/commercial.png 'Available only in PRO')
  - ### [completion](completion)
  - ### [datasource](datasource)
    - [datasource create](datasource-create)
    - [datasource update](datasource-update)
    - [datasource delete](datasource-delete)
    - [datasource list](datasource-list)
    - [datasource view](datasource-view)
    - [datasource move](datasource-move)
  - ### [driver](driver)
    - [driver list](driver-list)
  - ### [project](project)
    - [project list](project-list)
    - [project create](project-create)
    - [project delete](project-delete)
    - [project rename](project-rename)
  - ### [cloud](cloud) ![](images/commercial.png 'Available only in PRO')
    - [cloud list](cloud-list) ![](images/commercial.png 'Available only in PRO')
    - [cloud test](cloud-test) ![](images/commercial.png 'Available only in PRO')
  - ### [mcp](mcp) ![](images/commercial.png 'Available only in PRO')
    - [mcp start](mcp-start) ![](images/commercial.png 'Available only in PRO')
    - [mcp configuration](mcp-configuration) ![](images/commercial.png 'Available only in PRO')
  - [sql](sql)
  - ### [meta](meta)  
    - #### [meta database](meta-database)  
      - [meta database list](meta-database-list)  
      - [meta database ddl](meta-database-ddl)  
    - #### [meta schema](meta-schema)  
      - [meta schema list](meta-schema-list)  
      - [meta schema ddl](meta-schema-ddl)  
    - #### [meta table](meta-table)  
      - [meta table list](meta-table-list)  
      - [meta table ddl](meta-table-ddl)
  - [auth-models](auth-models)
  - [network-handlers](network-handlers)
  - [secret-manager](secret-manager) ![](images/commercial.png 'Available only in PRO')
    - [secret-manager create](secret-manager-create) ![](images/commercial.png 'Available only in PRO')
    - [secret-manager update](secret-manager-update) ![](images/commercial.png 'Available only in PRO')
    - [secret-manager delete](secret-manager-delete) ![](images/commercial.png 'Available only in PRO')
    - [secret-manager list](secret-manager-list) ![](images/commercial.png 'Available only in PRO')
    - [secret-manager view](secret-manager-view) ![](images/commercial.png 'Available only in PRO')
- ## [Connection settings](Connection-Options)
- ## [Databases support](Supported-Databases)
- ## Administration
  - [Workspace location](Workspace-Location)
  - [Password protection](Security) ![](images/commercial.png 'Available only in PRO')
  - ### [Configuration files](Configuration-Files)
    - #### [data-sources.json reference](Data-Sources-Json-Reference)
      - [Auth model reference](Auth-Model-Reference)
      - [Network handlers reference](Network-Handlers-Reference)
      - [Bootstrap settings reference](Bootstrap-Settings-Reference)
      - [Pre-configure credentials](Pre-Configure-Credentials)
  - [Driver management](Driver-Management)
  - [Log files](Log-Files)
  - [Configure cloud providers](Configure-Cloud-Providers)
- ## [About dbvr](dbvr)
- ## Developer tools
  - [Build from sources](Build-from-sources)
  - [Developing in IDEA](Develop-in-IDEA)
  - [Contribute your code](Contribute-your-code)