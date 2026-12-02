<!-- frontmatter description="How to install dbvr and verify the CLI is ready to use." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Download dbvr](#download-dbvr)
- [Linux installation](#linux-installation)
  - [Debian and RPM packages](#debian-and-rpm-packages)
  - [Tar.gz archive](#tar.gz-archive)
- [Windows installation](#windows-installation)
- [macOS installation](#macos-installation)
  - [Add dbvr to PATH](#add-dbvr-to-path)
- [Import license](#import-license)
<!-- END doctoc -->


dbvr supports the following platforms:

- **Linux**: most modern glibc-based distributions
- **Windows**: Windows 10 or later
- **Windows Server**: Windows Server 2016 or later versions
- **macOS**: macOS 11 or later

## Download dbvr

Download dbvr from the [official page](https://dbeaver.com/dbvr#download).

The distribution format depends on the operating system.

## Linux installation

### Debian and RPM packages

1. Install the package
2. Verify the installation

    ```
    dbvr --version
    ```

### Tar.gz archive

1. Extract the archive:

    ```bash
    tar -xzf dbvr-*.tar.gz
    ```

2. Navigate to the extracted directory:

    ```bash
    cd dbvr-*/
    ```

3. Verify the installation:

    ```
    ./dbvr --version
    ```

    > **Tip**: To run `dbvr` from any directory, add its installation directory to PATH. 

## Windows installation

1. Extract or install dbvr

    > **Tip**: During installation, enable the **Add to PATH** option. This lets you run `dbvr` from any directory.

2. Verify the installation

    ```
    dbvr.exe --version
    ```

## macOS installation

1. Open the downloaded `.dmg`
2. Drag **dbvr.app** to **Applications** or another folder of your choice
3. Verify the installation

    ```
    /Applications/dbvr.app/Contents/MacOS/dbvr --version
    ```

    > **Tip**: To run `dbvr` from any directory, add its installation directory to PATH manually, or use the helper
    script `add-dbvr-to-path.sh`. [Learn more](#add-dbvr-to-path)

### Add dbvr to PATH

To run `dbvr` from any directory, run the helper script once.

1. Open a terminal
2. Run:

    ```
    /Applications/dbvr.app/Contents/MacOS/add-dbvr-to-path.sh
    ```

<!-- PRO versions: [CE] start -->
    > **Note**: For dbvr Community Edition, run:
    >
    > ```
    > /Applications/dbvr-ce.app/Contents/MacOS/add-dbvr-ce-to-path.sh
    > ```
<!-- PRO versions: [CE] end -->

3. Reload your shell configuration.

## Import license

After installation, [Import license](License-Management).