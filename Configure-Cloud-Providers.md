<!-- frontmatter description="Configure cloud providers in dbvr to use remote storage for SQL input and output." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Configuration](#configuration)
  - [AWS cloud configuration](#aws-cloud-configuration)
    - [AWS profile](#aws-profile)
    - [Access/secret keys](#access/secret-keys)
    - [Default credentials](#default-credentials)
  - [Azure cloud configuration](#azure-cloud-configuration)
    - [Azure default credentials](#azure-default-credentials)
    - [Enterprise application](#enterprise-application)
    - [Client secret](#client-secret)
    - [Client certificate](#client-certificate)
  - [GCP cloud configuration](#gcp-cloud-configuration)
    - [GCP default credentials](#gcp-default-credentials)
    - [Key file](#key-file)
    - [Web browser](#web-browser)
    - [OAuth (pregenerated)](#oauth-(pregenerated))
- [Verify connectivity](#verify-connectivity)
- [Use with sql](#use-with-sql)
<!-- END doctoc -->


Configure cloud providers in dbvr to use remote files in SQL commands.

Use this when your scripts or query results are stored in cloud storage instead of the local filesystem. For example, in
CI/CD pipelines or shared environments.

Cloud configurations are defined as JSON files in the workspace and allow dbvr to access Azure Blob Storage, Google
Cloud Storage, and Amazon S3.

## Configuration

Cloud configurations are stored as JSON files in the workspace metadata directory:

```
{workspace}/.metadata/.config/clouds/
```

> **Tip**: For details on workspace paths, see [Workspace location](Workspace-Location).

Each provider has its own file:

| File                | Provider             |
|---------------------|----------------------|
| `aws-clouds.json`   | Amazon S3            |
| `azure-clouds.json` | Azure Blob Storage   |
| `gcp-clouds.json`   | Google Cloud Storage |

Create or edit these files manually to add or update cloud configurations.

### AWS cloud configuration

Define AWS configs in `aws-clouds.json`.
Each config maps to one credential type from UI:

- [AWS profile](#aws-profile)
- [Access/secret keys](#accesssecret-keys)
- [Default credentials](#default-credentials)

> **Important**: Enable only one auth mode per config.

#### AWS profile

Uses a named profile from `~/.aws/credentials`.

```json
[
  {
    "defaultRegions": [
      "us-east-1"
    ],
    "credentials": {
      "profileName": "<profileName>"
    },
    "cloudId": "aws_profile",
    "cloudName": "AWS profile"
  }
]
```

> Configure the AWS profile using the AWS CLI. For setup steps,
> see [AWS CLI configuration](https://docs.aws.amazon.com/cli/v1/userguide/cli-configure-files.html).

#### Access/secret keys

Uses static credentials (access key + secret).

```json
[
  {
    "defaultRegions": [
      "us-east-1"
    ],
    "credentials": {
      "awsAccessKey": "<awsAccessKey>",
      "awsSecretKey": "<awsSecretKey>"
    },
    "cloudId": "aws_keys",
    "cloudName": "AWS (access/secret keys)"
  }
]
```

> **Warning**: Avoid hardcoding keys in CI.

#### Default credentials

Uses AWS default provider chain.

```json
[
  {
    "defaultRegions": [
      "us-east-1"
    ],
    "credentials": {
      "defaultAwsCredentials": true
    },
    "cloudId": "default_creds",
    "cloudName": "AWS default"
  }
]
```

> **Tip**: For details on how the default credential chain works and how to configure it,
> see [AWS SDK credential provider chain](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials-chain.html).

### Azure cloud configuration

Define Azure configs in `azure-clouds.json`.
Each config maps to one credential type from UI:

- [Default credentials](#azure-default-credentials)
- [Enterprise application](#enterprise-application)
- [Client secret](#client-secret)
- [Client certificate](#client-certificate)

> **Important**: Enable only one auth mode per config.

#### Azure default credentials

Uses Azure default credential chain.

```json
[
  {
    "credentials": {
      "authType": "DEFAULT"
    },
    "cloudId": "azure_default",
    "cloudName": "Azure default"
  }
]
```

#### Enterprise application

Uses Azure AD application (client ID + tenant).

```json
[
  {
    "credentials": {
      "authType": "ENTERPRISE",
      "clientId": "<clientId>",
      "tenantId": "<tenantId>"
    },
    "cloudId": "azure_app",
    "cloudName": "Azure enterprise app"
  }
]
```

#### Client secret

Uses client ID + tenant ID + client secret.

```json
[
  {
    "credentials": {
      "authType": "CLIENT_SECRET",
      "clientId": "<clientId>",
      "clientSecret": "<clientSecret>",
      "tenantId": "<tenantId>"
    },
    "cloudId": "azure_secret",
    "cloudName": "Azure (client secret)"
  }
]
```

> **Warning**: Avoid hardcoding secrets in CI.

#### Client certificate

Uses certificate-based authentication.

```json
[
  {
    "credentials": {
      "authType": "CLIENT_CERTIFICATE",
      "clientId": "<clientId>",
      "clientCertificatePath": "<pathToCert>",
      "tenantId": "<tenantId>"
    },
    "cloudId": "azure_cert",
    "cloudName": "Azure (certificate)"
  }
]
```

### GCP cloud configuration

Define GCP configs in `gcp-clouds.json`.
Each config maps to one credential type from UI:

- [Default credentials](#gcp-default-credentials)
- [Key file](#key-file)
- [Web browser](#web-browser)
- [OAuth (pregenerated)](#oauth-pregenerated)

> **Important**: Enable only one auth mode per config.

#### GCP default credentials

```json
[
  {
    "credentials": {
      "authType": "DEFAULT"
    },
    "cloudId": "gcp_default",
    "cloudName": "GCP default"
  }
]
```

#### Key file

```json
[
  {
    "credentials": {
      "authType": "SERVICE_ACCOUNT",
      "serviceAccountConfigPath": "<pathToJsonKey>"
    },
    "cloudId": "gcp_key",
    "cloudName": "GCP (key file)"
  }
]
```

#### Web browser

```json
[
  {
    "credentials": {
      "authType": "WEB_BROWSER"
    },
    "cloudId": "gcp_browser",
    "cloudName": "GCP (web browser)"
  }
]
```

> **Note**: Requires Google Cloud CLI (`gcloud`) to be installed and available in PATH.

#### OAuth (pregenerated)

```json
[
  {
    "credentials": {
      "authType": "OAUTH_PREGENERATED",
      "accessToken": "<accessToken>"
    },
    "cloudId": "gcp_oauth",
    "cloudName": "GCP (OAuth)"
  }
]
```

## Verify connectivity

After creating a configuration file, verify that dbvr can connect:

```
dbvr cloud list
dbvr cloud test azure
```

> See [`cloud list`](cloud-list) and [`cloud test`](cloud-test).

## Use with sql

Use cloud URIs with [`-in/-input-file`](sql#-input-file) and [`-out/-output-file`](sql#-output-file) in the
`sql` command.

Supported URI schemes:

| Provider             | URI format                                                       |
|----------------------|------------------------------------------------------------------|
| Azure Blob Storage   | `azb:///<path>?endpoint=https://<account>.blob.core.windows.net` |
| Google Cloud Storage | `gs://<bucket>/<path>`                                           |
| Amazon S3            | `s3:///<bucket>/<path>`                                          |

> For usage examples, see [how to use cloud storage with SQL](sql#use-cloud-storage-in-sql-commands).