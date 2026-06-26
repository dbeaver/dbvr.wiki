<!-- frontmatter description="Learn how dbvr stores database connection definitions using the data-sources.json file." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [dbvr.ini](#dbvr.ini)
  - [How to locate dbvr.ini](#how-to-locate-dbvr.ini)
  - [Pass the license file via dbvr.ini](#pass-the-license-file-via-dbvr.ini)
- [data-sources.json](#data-sources.json)
  - [How to Locate the data-sources.json](#how-to-locate-the-data-sources.json)
- [drivers.xml](#drivers.xml)
  - [How to locate drivers.xml](#how-to-locate-drivers.xml)
<!-- END doctoc -->


dbvr utilizes several configuration files to tailor the application to user needs. These files include:

- `dbvr.ini`
- `data-sources.json`
- `drivers.xml`

## dbvr.ini

Through modifications to `dbvr.ini`, you can configure application startup behavior and runtime options.

### How to locate dbvr.ini

The `dbvr.ini` file's location varies depending on the operating system and the method of installation. As a general
rule, you can find `dbvr.ini` in the directory where dbvr is installed. For macOS, specifically, it is located in
the `Contents/Eclipse` subfolder of the application.

Here are the common locations based on the operating system and installation method:

| Operating System | Location of `dbvr.ini`                                                            |
|------------------|-----------------------------------------------------------------------------------|
| **macOS**        | `./Applications/dbvr.app/Contents/Eclipse/dbvr.ini`.                              |
| **Windows**      | `C:\Program Files\dbvr\dbvr.ini` for a default installation.                      |
| **Linux**        | `/usr/share/dbvr/dbvr.ini` for installations via `.deb`, `.rpm`, or PPA packages. |

### Pass the license file via dbvr.ini

You can specify the path to the license file in your `dbvr.ini`. Place `-license` before `-vmargs`, and keep the parameter
and path on separate lines:

```
-license
C:\licenses\CL-1E1VNZNG-Z4BV.txt
```

> **Tip**: For details on locating `dbvr.ini`, see
> [Configuration files](Configuration-Files#how-to-locate-dbvrini).

## data-sources.json

dbvr uses the `data-sources.json` file to store and manage database connection definitions. The file contains connection
metadata, driver references, and connection-level settings.

> **Example**:
> 
> ```
> "postgres-jdbc-161537836e8-3e0957d039995715": {
>   "provider": "postgresql",
>   "driver": "postgres-jdbc",
>   "name": "PostgreSQL - postgres",
>   "save-password": true,
>   "show-system-objects": true,
>   "read-only": false,
>   "folder": "PG",
>   "lockPassword": "2ba81a47c5512d9e23c435c1f29373cb"
> }
> ```

### How to Locate the data-sources.json

The file is located at `./workspace6/General/.dbeaver/data-sources.json` relative to the dbvr workspace on all operating
systems.

> **Tip**: For details on workspace paths, see [Workspace location](Workspace-Location).

## drivers.xml

dbvr stores driver definitions in the `drivers.xml` file. Since dbvr has no graphical Driver Manager, you edit this file
directly to add a custom driver, set a driver parameter, or add a library to an existing driver.

> For details on editing this file, see
> [Driver management](Driver-Management#configure-drivers-with-driversxml).

### How to locate drivers.xml

The file is located at `./workspace6/.metadata/.config/drivers.xml` relative to the dbvr workspace on all operating
systems.

> **Tip**: For details on workspace paths, see [Workspace location](Workspace-Location).