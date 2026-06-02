<!-- frontmatter description="How to manage dbvr licenses in command-line and configuration-based environments." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [License configuration](#license-configuration)
<!-- END doctoc -->


To enable dbvr, load the license text you receive after purchase. The license text is sent by email and is also
available in your personal account on [dbeaver.com](https://dbeaver.com/). 

## License configuration

dbvr provides multiple ways to use a license:

- Import the license into the workspace - see [`import-license`](import-license).
- Use an external license file with the global [`license`](Reference#global-options) option.
- Define the license file in `dbvr.ini`. [Learn more](Configuration-Files#pass-the-license-file-via-dbvrini)

To view or remove imported licenses, use [`list-license`](list-license) and [`delete-license`](delete-license).

> **Tip**: The approach you choose depends on your environment:
>
> - Use `import-license` when you manage a persistent workspace.
> - Use `-license` when working in portable mode, CI/CD pipelines, containers, or temporary environments.