<!-- frontmatter description="How to manage dbvr licenses in command-line and configuration-based environments." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [License configuration](#license-configuration)
  - [Use an environment variable](#use-an-environment-variable)
<!-- END doctoc -->


To enable dbvr, load the license text you receive after purchase. The license text is sent by email and is also
available in your personal account on [dbeaver.com](https://dbeaver.com/). 

## License configuration

dbvr provides multiple ways to use a license:

- Import the license into the workspace - see [`import-license`](import-license).
- Use an external license file with the global [`license`](Reference#global-options) option.
- Set `DBVR_LICENSE_CUSTOM_PATH` for the dbvr process.
- Define the license file in `dbvr.ini`. [Learn more](Configuration-Files#pass-the-license-file-via-dbvrini)

To view or remove imported licenses, use [`list-license`](list-license) and [`delete-license`](delete-license).

> **Tip**: The approach you choose depends on your environment:
>
> - Use `import-license` when you manage a persistent workspace.
> - Use `-license` when working in portable mode, CI/CD pipelines, containers, or temporary environments.

### Use an environment variable

Set `DBVR_LICENSE_CUSTOM_PATH` to the path of a valid, non-expired license file, and run the command:

```bash
DBVR_LICENSE_CUSTOM_PATH=/path/to/license.txt dbvr <command>
```

The `-license` option takes precedence over `DBVR_LICENSE_CUSTOM_PATH`, including when you set `-license` in `dbvr.ini`.