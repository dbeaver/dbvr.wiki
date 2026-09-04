<!-- frontmatter description="Manage secret manager configurations in dbvr - create, update, delete, list, and view stored secrets." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Commands](#commands)
<!-- END doctoc -->

`secret-manager` - manage secret manager configurations in dbvr.

## Synopsis

```
dbvr secret-manager [-hV] [COMMAND]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

By default, database credentials are stored in the [workspace](Workspace-Location) configuration. Secret managers let you avoid that - instead
of putting passwords into config files, dbvr fetches them from an external secrets service at runtime. This keeps
credentials out of the workspace and makes it easier to rotate them without updating datasource configurations.

Supported secret managers:

| Secret manager                          | Description                                                                                                  | Documentation                                                                                                                            |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **AWS Secrets Manager**                 | Managed service from AWS for storing and retrieving secrets securely. Requires IAM permissions.              | [AWS documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-net-applications-security/configure-asm.html) |
| **AWS Systems Manager Parameter Store** | AWS service for storing configuration data and secrets. Integrates with IAM and supports encryption via KMS. | [AWS documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)                   |
| **Azure Key Vault**                     | Managed Azure service for storing and accessing secrets. Uses Microsoft Entra ID for access control.         | [Microsoft documentation](https://learn.microsoft.com/azure/key-vault/)                                                                  |
| **HashiCorp Vault**                     | Open-source tool for managing secrets and protecting sensitive data. Supports fine-grained access control.   | [HashiCorp documentation](https://developer.hashicorp.com/vault/docs)                                                                    |
| **CyberArk**                            | Enterprise-grade security platform designed for managing privileged access and secrets.                      | [CyberArk documentation](https://www.cyberark.com/)                                                                                      |
| **Google Cloud Secret Manager**         | Managed service from Google Cloud for storing and accessing secrets. Uses IAM for access control.            | [Google Cloud documentation](https://cloud.google.com/secret-manager/docs)                                                               |

Before configuring a secret provider in dbvr, ensure that:

- Secret provider is set up.
- You have the necessary access permissions.

> - See [step-by-step example](Secret-Provider-Setup-Example) for a complete walkthrough.
> - For information on secret name formats and supported fields, see [Secret requirements](Secret-Requirements).

To use a secret manager with a datasource, pass `--secret-manager` and `--secret-name` to
[`datasource create`](datasource-create) or [`datasource update`](datasource-update).

You can create, update, view, list, or delete secret manager configurations from the command line.

## Commands

- [`create`](secret-manager-create)

  Create a new secret manager configuration.

- [`update`](secret-manager-update)

  Update an existing secret manager configuration.

- [`delete`](secret-manager-delete)

  Delete a secret manager configuration.

- [`list`](secret-manager-list)

  List all configured secret managers.

- [`view`](secret-manager-view)

  View the full configuration of a specific secret manager.