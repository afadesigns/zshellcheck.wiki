# ZShellCheck

```
 mmmmmm  mmmm  #             ""#    ""#      mmm  #                    #
     #" #"   " # mm    mmm     #      #    m"   " # mm    mmm    mmm   #   m
   m#   "#mmm  #"  #  #"  #    #      #    #      #"  #  #"  #  #"  "  # m"
  m"        "# #   #  #""""    #      #    #      #   #  #""""  #      #"#
 ##mmmm "mmm#" #   #  "#mm"    "mm    "mm   "mmm" #   #  "#mm"  "#mm"  #  "m
```

ZShellCheck is the **definitive static analysis and development suite for the entire Zsh ecosystem**, meticulously engineered as the comprehensive Zsh equivalent of ShellCheck for Bash, uniquely offering intelligent automatic fixes, advanced formatting capabilities, and deep code analysis for unparalleled Zsh script, function, and configuration quality, performance, and reliability.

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

**Note:** Due to limitations of GitHub Wiki's Markdown rendering, the list of Katas below cannot be made directly foldable. Please use the "Katas (Checks)" section in the sidebar for easy navigation to detailed documentation for each individual Kata.

The following meticulously crafted checks are currently implemented in ZShellCheck. Click on any Kata ID for a detailed description, bad/good examples, and configuration information:

| ID | Title |
| :--- | :--- |
| **[[Katas/ZC1001 | ZC1001]]** | Use ${} for array element access |
| **[[Katas/ZC1002 | ZC1002]]** | Use $(...) instead of backticks |
| **[[Katas/ZC1003 | ZC1003]]** | Use `((...))` for arithmetic comparisons instead of `[` or `test` |
| **[[Katas/ZC1005 | ZC1005]]** | Use whence instead of which |
| **[[Katas/ZC1006 | ZC1006]]** | Prefer [[ over test for tests |
| **[[Katas/ZC1007 | ZC1007]]** | Avoid using `chmod 777` |
| **[[Katas/ZC1008 | ZC1008]]** | Use `$(())` for arithmetic operations | 
| **[[Katas/ZC1009 | ZC1009]]** | Use `((...))` for C-style arithmetic | 
| **[[Katas/ZC1010 | ZC1010]]** | Use [[ ... ]] instead of [ ... ] | 
| **[[Katas/ZC1011 | ZC1011]]** | Use `git` porcelain commands instead of plumbing commands | 
| **[[Katas/ZC1012 | ZC1012]]** | Use `read -r` to prevent backslash escaping | 
| **[[Katas/ZC1013 | ZC1013]]** | Use `((...))` for arithmetic operations instead of `let` | 
| **[[Katas/ZC1014 | ZC1014]]** | Use `git switch` or `git restore` instead of `git checkout` | 
| **[[Katas/ZC1015 | ZC1015]]** | Use `$(...)` for command substitution instead of backticks | 
| **[[Katas/ZC1017 | ZC1017]]** | Use `print -r` to print strings literally | 
| **[[Katas/ZC1018 | ZC1018]]** | Use `((...))` for C-style arithmetic instead of `expr` | 
| **[[Katas/ZC1019 | ZC1019]]** | Use `whence` instead of `which` | 
| **[[Katas/ZC1020 | ZC1020]]** | Use `[[ ... ]]` for tests instead of `test` | 
| **[[Katas/ZC1021 | ZC1021]]** | Use symbolic permissions with `chmod` instead of octal | 
| **[[Katas/ZC1022 | ZC1022]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1023 | ZC1023]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1024 | ZC1024]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1025 | ZC1025]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1026 | ZC1026]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1027 | ZC1027]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1028 | ZC1028]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1029 | ZC1029]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1030 | ZC1030]]** | Use `printf` instead of `echo` | 
| **[[Katas/ZC1031 | ZC1031]]** | Use `#!/usr/bin/env zsh` for portability | 
| **[[Katas/ZC1032 | ZC1032]]** | Use `((...))` for C-style incrementing | 
| **[[Katas/ZC1033 | ZC1033]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1034 | ZC1034]]** | Use `command -v` instead of `which` | 
| **[[Katas/ZC1035 | ZC1035]]** | Use `$((...))` for arithmetic expansion | 
| **[[Katas/ZC1036 | ZC1036]]** | Prefer `[[ ... ]]` over `test` command | 
| **[[Katas/ZC1037 | ZC1037]]** | Use 'print -r --' for variable expansion | 
| **[[Katas/ZC1038 | ZC1038]]** | Avoid useless use of cat | 
| **[[Katas/ZC1039 | ZC1039]]** | Avoid `rm` with root path | 
| **[[Katas/ZC1040 | ZC1040]]** | Use (N) nullglob qualifier for globs in loops | 
| **[[Katas/ZC1041 | ZC1041]]** | Do not use variables in printf format string | 
| **[[Katas/ZC1042 | ZC1042]]** | Use "$@" to iterate over arguments | 
| **[[Katas/ZC1043 | ZC1043]]** | Use `local` for variables in functions | 
| **[[Katas/ZC1044 | ZC1044]]** | Check for unchecked `cd` commands | 
| **[[Katas/ZC1045 | ZC1045]]** | Declare and assign separately to avoid masking return values | 
| **[[Katas/ZC1046 | ZC1046]]** | Avoid `eval` | 
| **[[Katas/ZC1047 | ZC1047]]** | Avoid `sudo` in scripts | 
| **[[Katas/ZC1048 | ZC1048]]** | Avoid `source` with relative paths | 
| **[[Katas/ZC1049 | ZC1049]]** | Prefer functions over aliases | 
| **[[Katas/ZC1050 | ZC1050]]** | Avoid iterating over `ls` output | 
| **[[Katas/ZC1051 | ZC1051]]** | Quote variables in `rm` to avoid globbing | 
| **[[Katas/ZC1052 | ZC1052]]** | Avoid `sed -i` for portability | 
| **[[Katas/ZC1053 | ZC1053]]** | Silence `grep` output in conditions | 
| **[[Katas/ZC1054 | ZC1054]]** | Use POSIX classes in regex/glob | 
| **[[Katas/ZC1055 | ZC1055]]** | Use `[[ -n/-z ]]` for empty string checks | 
| **[[Katas/ZC1056 | ZC1056]]** | Avoid `$((...))` as a statement | 
| **[[Katas/ZC1057 | ZC1057]]** | Avoid `ls` in assignments | 
| **[[Katas/ZC1058 | ZC1058]]** | Avoid `sudo` with redirection | 
| **[[Katas/ZC1059 | ZC1059]]** | Use `${var:?}` for `rm` arguments | 
| **[[Katas/ZC1060 | ZC1060]]** | Avoid `ps | grep` without exclusion | 
| **[[Katas/ZC1061 | ZC1061]]** | Prefer `{start..end}` over `seq` | 
| **[[Katas/ZC1062 | ZC1062]]** | Prefer `grep -E` over `egrep` | 
| **[[Katas/ZC1063 | ZC1063]]** | Prefer `grep -F` over `fgrep` | 
| **[[Katas/ZC1064 | ZC1064]]** | Prefer `command -v` over `type` | 
| **[[Katas/ZC1065 | ZC1065]]** | Ensure spaces around `[` and `[[` | 
| **[[Katas/ZC1066 | ZC1066]]** | Avoid iterating over `cat` output | 
| **[[Katas/ZC1067 | ZC1067]]** | Separate `export` and assignment to avoid masking return codes | 
| **[[Katas/ZC1068 | ZC1068]]** | Use `add-zsh-hook` instead of defining hook functions directly | 
| **[[Katas/ZC1069 | ZC1069]]** | Avoid `local` outside of functions | 
| **[[Katas/ZC1070 | ZC1070]]** | Use `builtin` or `command` to avoid infinite recursion in wrapper functions | 
| **[[Katas/ZC1071 | ZC1071]]** | Use `+=` for appending to arrays | 
| **[[Katas/ZC1072 | ZC1072]]** | Use `awk` instead of `grep | awk` | 
| **[[Katas/ZC1073 | ZC1073]]** | Unnecessary use of `$` in arithmetic expressions | 

## Configuration

Tailor ZShellCheck to your project by creating a `.zshellcheckrc` file in your project root:

```yaml
disabled_katas:
  - ZC1005
  - ZC1011
```