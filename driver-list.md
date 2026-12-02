<!-- frontmatter description="List supported database drivers in dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Options](#options)
  - [--provider](#--provider)
  - [--show-properties](#--show-properties)
- [Example](#example)
<!-- END doctoc -->


## Synopsis

```
dbvr driver list [-hV] [--show-properties]
                       [--provider=<providerId>]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Show the list of database drivers supported by dbvr.

The output is grouped by provider.

## Options

### --provider

```
--provider=<providerId>
```

Filter the list by provider ID.

Use this option to display only drivers that belong to a specific provider.

> **Example**:
>
> ```
> dbvr driver list --provider=postgresql
> ```

### --show-properties

```
--show-properties
```

Show property details, including property IDs, for each driver.

## Example

```
dbvr driver list --provider=postgresql
```

Sample output:

```
postgresql (PostgreSQL)
    postgres-cockroach-jdbc (CockroachDB)
    postgres-cratedb-jdbc (CrateDB)
    postgres-materialize-jdbc (Materialize)
    postgres-jdbc (PostgreSQL)
    postgres-risingwave-jdbc (RisingWave)
    postgres-timescale-jdbc (TimescaleDB)
    yellowbrick-jdbc (Yellowbrick)
    postgres-yugabytedb-jdbc (YugabyteDB)
```

For each provider, dbvr prints:

- The provider ID followed by its name in parentheses.
- Each driver ID followed by its name in parentheses, with a `[Disabled]` suffix for disabled drivers.
- Driver property details when you use `--show-properties`.