<!-- frontmatter description="Import a product license into the dbvr workspace from the command line." -->
> **Note**: This feature is not available in dbvr Community.
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Options](#options)
  - [--input-file](#--input-file)
  - [-license-text](#-license-text)
- [Examples](#examples)
<!-- END doctoc -->

`import-license` - import a product license into the dbvr workspace.

## Synopsis

```
dbvr import-license [-hV]
                    [-in=<inputFile> | --input-file=<inputFile>]
                    [-license-text=<licenseText>]
```

> **Tip**: You can also use [global options](Reference#global-options) with this command.

## Description

Import a product license into the current workspace.

After import, the license is stored inside the workspace and reused automatically.

## Options

### --input-file

```
-in, --input-file=<inputFile>
```

Read the full license text from a `.txt` file.

### -license-text

```
-license-text=<licenseText>
```

Pass the full license text directly in the command line.

## Examples

Import a license from a file:

```
dbvr import-license -in=path/to/license.txt
```

Import a license by passing the text directly:

```
dbvr import-license -license-text="-- DBVR Pro LICENSE - CL-1R1MFDNG-Z4BY
-- Starts at 2026-02-04 13:41:26.0 to DBeaver / Name Surname //
CzIo/+XWhmo3y2/8MG76L37cFhBxJ7SLrC6Tc+WponbGTlzSofjcFDCp09WsCnfXgh8KppOosQXm
anvddG4Rcd08NZkYT4Nr9Slbywur0wwKZI6ofhfI0diDE0tO+44LR2mSphJYxoT/BuwaHMGD3JIe
sXDCdBrgESXD5rma00EbIfBE/3oMOj/RUE9A/n63mz+BVKGfVvMt6wxn1KuLN0PvKYoEHOFLxa2R
nUbnSrpEGhVKSJDflkHFJKDDHSFkjHDLKFJHSKDJFh332JDHKAADfQX+UspaKUnDwCPH/ViR4Ps9
ruMsHWdG3q+nm0Q56GN6nfU74zkCbWq3MDbFSQ=="
```