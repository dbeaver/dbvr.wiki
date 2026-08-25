<!-- frontmatter description="Reference for auth-model and auth-properties fields in data-sources.json. Lists parameters for each supported authentication model." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [How to configure authentication](#how-to-configure-authentication)
- [All auth models](#all-auth-models)
<!-- END doctoc -->


The `auth-model` field in a connection's `configuration` selects the authentication method. The keys you put in
`auth-properties` depend on the selected model.

> **Note**: `auth-properties` only appears in `data-sources.json` when you pre-configure credentials manually. After the first
> connection with `save-password: true`, dbvr encrypts the credentials and removes `auth-properties` from the file.
> In a working connection you'll only see `auth-model` — the credentials are in the encrypted store.

<div></div>

> **Tip**: To pre-configure credentials in `data-sources.json` so connections authenticate automatically, see
> [Pre-configure credentials](Pre-Configure-Credentials).

## How to configure authentication

Here is an example of a common auth model.

To set up username and password authentication, specify the ID that matches your database. Use `native` for most
standard connections like PostgreSQL or MySQL.

Once you select the appropriate ID, add the following fields to your configuration:

| Field          | Description       |
|----------------|-------------------|
| `userName`     | Database username |
| `userPassword` | Database password |

> **Example**:
>
> ```json
> {
>   "auth-model": "native",
>   "auth-properties": {
>     "userName": "postgres",
>     "userPassword": "secret"
>   }
> }
> ```

## All auth models

For the full list of models available for your driver, run:

```
dbvr auth-models --driver=<driver-id>
```