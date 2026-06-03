<!-- frontmatter description="Test connectivity to a configured cloud in dbvr from the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required argument](#required-argument)
- [Example](#example)
<!-- END doctoc -->

`cloud test` - test connectivity to a configured cloud.

## Synopsis

```
dbvr cloud test [-hV] <cloudId>
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Test whether dbvr can connect to the specified cloud configuration.

Use this command to verify that your cloud configuration is correct before running commands that use cloud providers.

## Required argument

`<cloudId>`

The ID of the cloud configuration to test. Use [`cloud list`](cloud-list) to see available configurations.

## Example

Test connectivity to the Azure cloud configuration:

```
dbvr cloud test azure
```

Sample output on success:

```
Connecting to Azure
Acquire Azure profile
	Retrieve information about subscriptions
Connecting to Azure
Ok
```

> **Tip**: For information on how to create and configure cloud JSON files,
> see [Configure cloud providers](Configure-Cloud-Providers).