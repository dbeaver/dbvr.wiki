<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
- [Open dbvr in IDEA](#open-dbvr-in-idea)
- [Configure code style](#configure-code-style)
<!-- END doctoc -->


This guide covers how to open the dbvr project in IDEA, write and compile code, and run and debug it using IDEA's Java
debugger.

Opening the project and understanding its module structure is simple. Running or debugging is harder: it requires an
Eclipse runtime workspace, which is an Eclipse-only feature that IntelliJ IDEA doesn't support natively.

## Prerequisites

- Java, Maven, and Git - see [Build from sources](Build-from-sources)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)

## Open dbvr in IDEA

1. Create a folder for your repositories and navigate to it (for example `dbvr-community`):

   ```sh
   mkdir dbvr-community && cd dbvr-community
   ```

2. Clone all required repositories into the same folder:

   ```shell
   git clone https://github.com/dbeaver/dbeaver-common.git
   git clone https://github.com/dbeaver/dbeaver.git
   git clone https://github.com/dbeaver/dbvr.git
   git clone https://github.com/dbeaver/idea-rcp-launch-config-generator.git
   git clone https://github.com/dbeaver/dbeaver-osgi-common.git
   git clone https://github.com/dbeaver/datadam-api.git
   git clone https://github.com/dbeaver/checkstyle-nullability-annotations.git
   ```

   > **Note**: all repositories must be in the same folder so the relative paths in the Maven build resolve correctly.

3. Navigate to the cloned dbvr repository: `cd dbvr`.
4. Navigate to `product/aggregate` and run the build. This triggers Maven tools that generate dynamic source code.

   ```shell
   mvn clean package
   ```

5. Run the `tools/generate_workspace` script. After dependencies download and IDEA configurations are created, a
   `dbeaver-workspace` folder appears in the root `dbvr-community` folder.
6. Open IntelliJ IDEA and open the `dbvr-community/dbeaver-workspace/dbvr-ce` folder. It contains all launch configurations.
7. Select a run configuration (for example, **Run dbvr**) and click **Run**.
8. To run dbvr with a specific command, open the configuration via **Edit Configurations** and add the command in the 
   **Program arguments** field, on the line below `dbvr`. 

    > For available commands, see [Reference](Reference).

## Configure code style

1. Install the [CheckStyle plugin](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea).
2. Open **Settings -> CheckStyle**.
3. Add new **Third-party Checks** from `checkstyle-nullability-annotations/target/checkstyle-nullability-annotations-latest.jar`.

   ![](images/development/idea/check-style-plugin-import-config.png)

4. Import the CheckStyle config file `dbeaver-common/.github/dbeaver-checkstyle-config.xml` into the **Code style scheme**.

   ![](images/development/idea/code-style-from-check-style-config.png)