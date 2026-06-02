<!-- frontmatter description="How to install dbvr and verify the CLI is ready to use." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Download dbvr](#download-dbvr)
- [Linux installation](#linux-installation)
  - [Debian and RPM packages](#debian-and-rpm-packages)
  - [Zip archive](#zip-archive)
- [Windows installer](#windows-installer)
- [macOS installation](#macos-installation)
  - [Add dbvr to PATH](#add-dbvr-to-path)
- [Activate license](#activate-license)
<!-- END doctoc -->


dbvr supports the following platforms:

- **Linux**: most modern distributions
- **Windows**: Windows 10 or later
- **Windows Server**: Windows Server 2016 or later versions
- **macOS**: macOS 11 or later

## Download dbvr

Download dbvr from the [official page](https://dbeaver.com/download/dbvr/).

The distribution format depends on the operating system.

## Linux installation

### Debian and RPM packages

1. Install the package
2. Verify the installation

    ```
    dbvr --version
    ```

### Zip archive

To install dbvr manually without using an installer:

1. Extract the contents of the archive
2. Verify the installation

    ```
    ./dbvr --version
    ```

    > **Tip**: To run `dbvr` from any directory, add its installation directory to PATH. 

## Windows installer

On Windows, dbvr is distributed as an executable.

1. Extract or install dbvr

    > **Tip**: During installation, enable the **Add to PATH** option. This lets you run `dbvr` from any directory.

2. Verify the installation

    ```
    dbvr.exe --version
    ```

## macOS installation

1. Open the downloaded `.dmg`
2. Drag **dbvr.app** to the **Applications** folder
3. Verify the installation

    ```
    dbvr --version
    ```

    > **Tip**: To run `dbvr` from any directory, add its installation directory to PATH manually, or use the helper
    script `add-dbvr-pro-to-path.sh`. [Learn more](#add-dbvr-to-path)

### Add dbvr to PATH

To make `dbvr` available as a regular command, run the helper script once.

1. Open Terminal
2. Run:

    ```
    /Applications/dbvr.app/Contents/MacOS/add-dbvr-pro-to-path.sh
    ```

3. Apply changes:

    ```
    source ~/.zshenv
    ```

## Activate license

After installation, [Import license](License-Management).