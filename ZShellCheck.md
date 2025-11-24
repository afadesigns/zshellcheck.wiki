# ZShellCheck

ZShellCheck is the **definitive static analysis and development suite for the entire Zsh ecosystem**, engineered to be the **comprehensive Zsh equivalent of ShellCheck for Bash**. Moving beyond conventional linting, ZShellCheck offers a robust set of tools including **intelligent automatic fixes, advanced formatting capabilities, and deep code analysis**, providing a world-class solution for maintaining impeccable Zsh script, function, and configuration quality, performance, and reliability.

By parsing Zsh code (scripts, functions, `.zshrc` files) into an Abstract Syntax Tree (AST) and applying a meticulously curated series of checks ("Katas"), ZShellCheck precisely identifies and addresses a wide spectrum of issues, from syntax errors and portability concerns to performance bottlenecks and adherence to best practices.

## Inspiration

ZShellCheck draws significant inspiration from the esteemed `ShellCheck` project, a powerful static analysis tool for `sh`/`bash` scripts. While `ZShellCheck` is an independent development with a native focus on Zsh's unique syntax and semantics, `ShellCheck`'s commitment to improving shell script quality served as a guiding principle in our mission to provide an equally robust and tailored solution for the Zsh community.

## Features

*   **Zsh-Native Parsing:** Full understanding and handling of Zsh's unique constructs, including `[[ ... ]]`, `(( ... ))`, advanced arrays, associative arrays, and parameter expansion modifiers, applicable across scripts, functions, and configuration files.
*   **Extensible Katas:** A modular system where rules are implemented as independent "Katas," allowing for easy expansion, customization, and precise control over checks.
*   **Highly Configurable:** Tailor ZShellCheck's behavior to your project's needs by enabling or disabling specific checks via a flexible `.zshellcheckrc` configuration file.
*   **Seamless Integration:** Designed for effortless integration into modern development workflows, supporting `pre-commit` hooks and continuous integration (CI) pipelines to enforce quality at every stage.
*   **Automated Fixes (Planned):** Future versions will include capabilities for automatically resolving common issues, streamlining code maintenance.
*   **Code Formatting (Planned):** Upcoming features will provide built-in Zsh script and configuration formatting to ensure consistent style across your codebase.

## Installation

### From Source

```bash
go install github.com/afadesigns/zshellcheck/cmd/zshellcheck@latest
```

### Pre-commit Hook

Integrate ZShellCheck into your Git workflow by adding this to your `.pre-commit-config.yaml`:

```yaml
-   repo: https://github.com/afadesigns/zshellcheck
    rev: main # or specific tag for stability
    hooks:
    -   id: zshellcheck
```

## Usage

Run ZShellCheck against your Zsh code:

```bash
zshellcheck [flags] <file1.zsh> [file2.zsh]...
```

**Flags:**
- `-format [text|json]`: Specify the output format for violations (default: "text").

## Implemented Checks (Katas)

The following meticulously crafted checks are currently implemented in ZShellCheck:

| ID | Title |
| :--- | :--- |
| **ZC1001** | Use ${} for array element access |
| **ZC1002** | Use $(...) instead of backticks |
| **ZC1003** | Use `((...))` for arithmetic comparisons instead of `[` or `test` |
| **ZC1005** | Use whence instead of which |
| **ZC1006** | Prefer [[ over test for tests |
| **ZC1007** | Avoid using `chmod 777` |
| **ZC1008** | Use `$(())` for arithmetic operations | 
| **ZC1009** | Use `((...))` for C-style arithmetic | 
| **ZC1010** | Use [[ ... ]] instead of [ ... ] | 
| **ZC1011** | Use `git` porcelain commands instead of plumbing commands | 
| **ZC1012** | Use `read -r` to prevent backslash escaping | 
| **ZC1013** | Use `((...))` for arithmetic operations instead of `let` | 
| **ZC1014** | Use `git switch` or `git restore` instead of `git checkout` | 
| **ZC1015** | Use `$(...)` for command substitution instead of backticks | 
| **ZC1017** | Use `print -r` to print strings literally | 
| **ZC1018** | Use `((...))` for C-style arithmetic instead of `expr` | 
| **ZC1019** | Use `whence` instead of `which` | 
| **ZC1020** | Use `[[ ... ]]` for tests instead of `test` | 
| **ZC1021** | Use symbolic permissions with `chmod` instead of octal | 
| **ZC1022** | Use `$((...))` for arithmetic expansion | 
| **ZC1023** | Use `$((...))` for arithmetic expansion | 
| **ZC1024** | Use `$((...))` for arithmetic expansion | 
| **ZC1025** | Use `$((...))` for arithmetic expansion | 
| **ZC1026** | Use `$((...))` for arithmetic expansion | 
| **ZC1027** | Use `$((...))` for arithmetic expansion | 
| **ZC1028** | Use `$((...))` for arithmetic expansion | 
| **ZC1029** | Use `$((...))` for arithmetic expansion | 
| **ZC1030** | Use `printf` instead of `echo` | 
| **ZC1031** | Use `#!/usr/bin/env zsh` for portability | 
| **ZC1032** | Use `((...))` for C-style incrementing | 
| **ZC1033** | Use `$((...))` for arithmetic expansion | 
| **ZC1034** | Use `command -v` instead of `which` | 
| **ZC1035** | Use `$((...))` for arithmetic expansion | 
| **ZC1036** | Prefer `[[ ... ]]` over `test` command | 
| **ZC1037** | Use 'print -r --' for variable expansion | 
| **ZC1038** | Avoid useless use of cat | 
| **ZC1039** | Avoid `rm` with root path | 
| **ZC1040** | Use (N) nullglob qualifier for globs in loops | 
| **ZC1041** | Do not use variables in printf format string | 
| **ZC1042** | Use "$@" to iterate over arguments | 
| **ZC1043** | Use `local` for variables in functions | 
| **ZC1044** | Check for unchecked `cd` commands | 
| **ZC1045** | Declare and assign separately to avoid masking return values | 
| **ZC1046** | Avoid `eval` | 
| **ZC1047** | Avoid `sudo` in scripts | 
| **ZC1048** | Avoid `source` with relative paths | 
| **ZC1049** | Prefer functions over aliases | 
| **ZC1050** | Avoid iterating over `ls` output | 
| **ZC1051** | Quote variables in `rm` to avoid globbing | 
| **ZC1052** | Avoid `sed -i` for portability | 
| **ZC1053** | Silence `grep` output in conditions | 
| **ZC1054** | Use POSIX classes in regex/glob | 
| **ZC1055** | Use `[[ -n/-z ]]` for empty string checks | 
| **ZC1056** | Avoid `$((...))` as a statement | 
| **ZC1057** | Avoid `ls` in assignments | 
| **ZC1058** | Avoid `sudo` with redirection | 
| **ZC1059** | Use `${var:?}` for `rm` arguments | 
| **ZC1060** | Avoid `ps | grep` without exclusion | 
| **ZC1061** | Prefer `{start..end}` over `seq` | 
| **ZC1062** | Prefer `grep -E` over `egrep` | 
| **ZC1063** | Prefer `grep -F` over `fgrep` | 
| **ZC1064** | Prefer `command -v` over `type` | 
| **ZC1065** | Ensure spaces around `[` and `[[` | 
| **ZC1066** | Avoid iterating over `cat` output | 
| **ZC1067** | Separate `export` and assignment to avoid masking return codes | 
| **ZC1068** | Use `add-zsh-hook` instead of defining hook functions directly | 
| **ZC1069** | Avoid `local` outside of functions | 
| **ZC1070** | Use `builtin` or `command` to avoid infinite recursion in wrapper functions | 
| **ZC1071** | Use `+=` for appending to arrays | 
| **ZC1072** | Use `awk` instead of `grep | awk` | 
| **ZC1073** | Unnecessary use of `$` in arithmetic expressions | 

## Configuration

Tailor ZShellCheck to your project by creating a `.zshellcheckrc` file in your project root:

```yaml
disabled_katas:
  - ZC1005
  - ZC1011
```
