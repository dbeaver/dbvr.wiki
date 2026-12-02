<!-- frontmatter description="Definitions of terms used in dbvr." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Cloud Storage](#cloud-storage)
- [Connection type](#connection-type)
- [Datasource](#datasource)
- [Network handler](#network-handler)
- [Project](#project)
- [Workspace](#workspace)
<!-- END doctoc -->


## Cloud Storage

A way to use cloud storage URIs for SQL input and output with Azure Blob Storage, Google Cloud Storage, and Amazon S3.
[Learn more](Configure-Cloud-Providers)

## Connection type

The datasource `type` value used to identify its environment, such as `dev`, `test`, or `prod`.

## Datasource

A database connection definition, also called a connection. It contains the driver, host, port or URL, credentials,
authentication model, and network settings. [Learn more](datasource)

## Network handler

A tunnel, SSL configuration, or proxy applied to a database connection. [Learn more](Network-Handlers-Reference)

## Project

A group of datasources organized by context, such as production, staging, development, team, or task. Every datasource
belongs to a project, and `General` is the default project. [Learn more](project)

## Workspace

The location where configuration and other application files are stored. This location is the `workspace6` folder inside
`DBeaverData`. [Learn more](Workspace-Location)