<!-- frontmatter description="Generate a shell completion script for dbvr from the command line." -->
<!-- META products: [CE, PRO] -->
<!-- START doctoc -->
#### Table of contents
- [Synopsis](#synopsis)
- [Description](#description)
- [Options](#options)
  - [shell](#shell)
- [Examples](#examples)
  - [Enable bash completion](#enable-bash-completion)
  - [Enable zsh completion](#enable-zsh-completion)
<!-- END doctoc -->

`completion` - generate shell completion scripts.

## Synopsis

```bash
dbvr completion [bash|zsh]
```

## Description

Generate a shell completion script and print it to standard output. Redirect the output to a file to save the script.

The `shell` argument is optional. Supported values are `bash` and `zsh`. If you omit the argument, dbvr generates a
bash completion script.

> **Tip**: If `dbvr` suggestions don't appear, turn on native shell completions in your terminal settings.

## Options

### shell

```bash
[bash|zsh]
```

Select the shell for the completion script.

## Examples

On Linux or macOS, generate the script, source it from your shell configuration file, and restart the terminal.

### Enable bash completion

1. Generate the completion script and save it to a file:

   ```bash
   dbvr completion > ~/.dbvr-completion.bash
   ```

2. Add the script to `.bashrc`:

   ```bash
   echo 'source ~/.dbvr-completion.bash' >> ~/.bashrc
   ```

3. Restart the terminal.

### Enable zsh completion

1. Generate the completion script and save it to a file:

   ```bash
   dbvr completion zsh > ~/.dbvr-completion.zsh
   ```

2. Add the script to `.zshrc`:

   ```bash
   echo 'source ~/.dbvr-completion.zsh' >> ~/.zshrc
   ```

3. Restart the terminal.