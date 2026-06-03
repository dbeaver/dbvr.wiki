<!-- frontmatter description="Update an existing secret manager configuration in dbvr from the command line." -->
<!-- META products: [PRO] -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Required argument](#required-argument)
- [AWS Secrets Manager options](#aws-secrets-manager-options)
  - [--aws.region](#--aws.region)
  - [--aws.cloudId](#--aws.cloudid)
  - [--aws.configurationName](#--aws.configurationname)
  - [--aws.description](#--aws.description)
- [CyberArk options](#cyberark-options)
  - [--cyberark.baseUrl](#--cyberark.baseurl)
  - [--cyberark.account](#--cyberark.account)
  - [--cyberark.username](#--cyberark.username)
  - [--cyberark.apiKey](#--cyberark.apikey)
  - [--cyberark.policyBranch](#--cyberark.policybranch)
  - [--cyberark.configurationName](#--cyberark.configurationname)
  - [--cyberark.trustCertificate](#--cyberark.trustcertificate)
  - [--cyberark.globalConfiguration](#--cyberark.globalconfiguration)
  - [--cyberark.description](#--cyberark.description)
- [Vault options](#vault-options)
  - [--vault.vaultUrl](#--vault.vaulturl)
  - [--vault.authType](#--vault.authtype)
  - [--vault.vaultJwtProviderId](#--vault.vaultjwtproviderid)
  - [--vault.token](#--vault.token)
  - [--vault.username](#--vault.username)
  - [--vault.password](#--vault.password)
  - [--vault.configurationName](#--vault.configurationname)
  - [--vault.vaultRoleClaim](#--vault.vaultroleclaim)
  - [--vault.globalConfiguration](#--vault.globalconfiguration)
  - [--vault.description](#--vault.description)
- [Example](#example)
<!-- END doctoc -->

## Synopsis

```
dbvr secret-manager update [-hV]
                           [--aws.region=<string> --aws.cloudId=<string>
                            --aws.configurationName=<string>
                            [--aws.description=<string>]
                           |
                            --cyberark.baseUrl=<string> --cyberark.account=<string>
                            --cyberark.username=<string> --cyberark.apiKey=<string>
                            --cyberark.policyBranch=<string>
                            --cyberark.configurationName=<string>
                            [--cyberark.trustCertificate=<true|false>]
                            [--cyberark.globalConfiguration=<true|false>]
                            [--cyberark.description=<string>]
                           |
                            --vault.vaultUrl=<string> --vault.authType=<value>
                            --vault.vaultJwtProviderId=<string>
                            --vault.token=<string> --vault.username=<string>
                            --vault.password=<string>
                            --vault.configurationName=<string>
                            [--vault.vaultRoleClaim=<string>]
                            [--vault.globalConfiguration=<true|false>]
                            [--vault.description=<string>]]
                           <configurationId>
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Update an existing secret manager configuration.

Use one of three provider-specific option groups - `--aws.*`, `--cyberark.*`, or `--vault.*` - to update connection
settings. All required options for the chosen provider must be specified.

> **Tip**: Run [`secret-manager view <id>`](secret-manager-view) before updating to see the current configuration.

## Required argument

```
<configurationId>
```

Specify the secret manager configuration ID. The value must match an existing configuration.

> **Tip**: Run [`secret-manager list`](secret-manager-list) to see available configurations and their IDs.

## AWS Secrets Manager options

### --aws.region

```
--aws.region=<string>
```

AWS region where the secrets are stored.

### --aws.cloudId

```
--aws.cloudId=<string>
```

AWS Cloud configuration ID used for authentication. Specifies which AWS Cloud profile to use to access the secrets.

### --aws.configurationName

```
--aws.configurationName=<string>
```

Display name for this configuration.

### --aws.description

```
--aws.description=<string>
```

Optional description.

## CyberArk options

### --cyberark.baseUrl

```
--cyberark.baseUrl=<string>
```

URL of the Conjur OSS server (for example, `https://conjur.example.com`).

### --cyberark.account

```
--cyberark.account=<string>
```

Conjur tenant or organization account name (for example, `myorg`).

### --cyberark.username

```
--cyberark.username=<string>
```

Conjur user ID used for authentication.

### --cyberark.apiKey

```
--cyberark.apiKey=<string>
```

API key associated with the Conjur user for `authn` login.

### --cyberark.policyBranch

```
--cyberark.policyBranch=<string>
```

Path to the policy namespace where secrets are stored (for example, `dev/app`).

### --cyberark.configurationName

```
--cyberark.configurationName=<string>
```

Display name for this configuration.

### --cyberark.trustCertificate

```
--cyberark.trustCertificate=<true|false>
```

Trust the CyberArk server's SSL certificate without manual import. Enable this if you're using a self-signed certificate
or connecting to a server whose certificate isn't trusted by default.

### --cyberark.globalConfiguration

```
--cyberark.globalConfiguration=<true|false>
```

Apply this configuration globally across all clients.

### --cyberark.description

```
--cyberark.description=<string>
```

Optional description.

## Vault options

### --vault.vaultUrl

```
--vault.vaultUrl=<string>
```

URL of the Vault server used to retrieve secrets.

### --vault.authType

```
--vault.authType=<value>
```

Authentication type. Accepted values: `OAUTH2`, `TOKEN`, `USERNAME_PASSWORD`.

### --vault.vaultJwtProviderId

```
--vault.vaultJwtProviderId=<string>
```

Path where the JWT authentication method is enabled in Vault (for example, `auth/jwt/`). Used when
`--vault.authType=OAUTH2`.

### --vault.token

```
--vault.token=<string>
```

Authentication token required to access the Vault server. Used when `--vault.authType=TOKEN`.

### --vault.username

```
--vault.username=<string>
```

Username for Vault authentication. Used when `--vault.authType=USERNAME_PASSWORD`.

### --vault.password

```
--vault.password=<string>
```

Password for Vault authentication. Used when `--vault.authType=USERNAME_PASSWORD`.

### --vault.configurationName

```
--vault.configurationName=<string>
```

Display name for this configuration.

### --vault.vaultRoleClaim

```
--vault.vaultRoleClaim=<string>
```

The claim in the JWT token that contains the Vault role name. If not set, the default role from the Vault provider is
used.

### --vault.globalConfiguration

```
--vault.globalConfiguration=<true|false>
```

Apply this configuration globally across all clients.

### --vault.description

```
--vault.description=<string>
```

Optional description.

## Example

Update the region and description of an AWS configuration:

```
dbvr secret-manager update aws-prod \
  --aws.region=eu-west-1 \
  --aws.cloudId=my-cloud-profile \
  --aws.configurationName="AWS Production" \
  --aws.description="Production secrets - EU region"
```

> For a complete walkthrough - including creating a Vault secret and using it with a datasource - see
> [Secret provider setup example](Secret-Provider-Setup-Example).