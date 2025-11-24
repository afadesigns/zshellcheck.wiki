# Getting Started with ZShellCheck

This guide will walk you through the essential steps to get ZShellCheck up and running, allowing you to start analyzing your Zsh code for quality and best practices.

## 1. Installation

ZShellCheck is written in Go and can be easily installed from source if you have a Go development environment configured.

### From Source

Ensure you have Go (version 1.23 or higher recommended) installed. Then, run:

```bash
go install github.com/afadesigns/zshellcheck/cmd/zshellcheck@latest
```

This command will download the `zshellcheck` source, compile it, and place the executable in your Go binary path (typically `$GOPATH/bin` or `$HOME/go/bin`), which should be in your system's `PATH`.

### Pre-commit Hook (Recommended)

To integrate ZShellCheck seamlessly into your development workflow and ensure code quality before commits, you can use it as a `pre-commit` hook.

1.  **Install `pre-commit`**: If you haven't already, install the `pre-commit` framework:
    ```bash
    pip install pre-commit
    # Or brew install pre-commit on macOS
    ```

2.  **Configure `.pre-commit-config.yaml`**: Add the following configuration to a file named `.pre-commit-config.yaml` in the root of your Zsh project:

    ```yaml
    # .pre-commit-config.yaml
    -   repo: https://github.com/afadesigns/zshellcheck
        rev: main # Use a specific tag for stability, e.g., v0.0.73
        hooks:
        -   id: zshellcheck
    ```
    *   **`repo`**: Points to the ZShellCheck GitHub repository.
    *   **`rev`**: Specifies the version or branch of ZShellCheck to use. It's highly recommended to use a [specific release tag](https://github.com/afadesigns/zshellcheck/releases) for stability.
    *   **`id`**: Refers to the `zshellcheck` hook defined within the repository.

3.  **Install the Hook**: From your project root, install the `pre-commit` hooks:
    ```bash
    pre-commit install
    ```
    Now, ZShellCheck will automatically run on your Zsh scripts every time you make a `git commit`.

## 2. Basic Usage

After installation, you can run ZShellCheck against your Zsh code files from your terminal.

### Analyzing Files

To analyze one or more Zsh script files, simply provide their paths:

```bash
zshellcheck my_script.zsh another_script.zsh
```

ZShellCheck will output any identified violations directly to your terminal.

### Output Formats

You can control the output format using the `-format` flag:

*   **Text (default)**: Human-readable output.
    ```bash
    zshellcheck -format text my_script.zsh
    ```

*   **JSON**: Machine-readable JSON output, useful for integration with other tools or CI systems.
    ```bash
    zshellcheck -format json my_script.zsh
    ```

### Configuration (Disabling Checks)

If you need to disable specific Katas (checks) for your project, create a `.zshellcheckrc` file in your project's root directory. This file uses YAML syntax.

**Example `.zshellcheckrc`**:

```yaml
disabled_katas:
  - ZC1005 # Example: Disable "Use whence instead of which"
  - ZC1011 # Example: Disable "Use git porcelain commands instead of plumbing commands"
```

Any Katas listed under `disabled_katas` will be skipped by ZShellCheck when analyzing your project.

## What's Next?

*   Explore the [Implemented Checks (Katas)](/ZShellCheck) to understand the types of issues ZShellCheck identifies.
*   Learn how to [Contribute](/Contributing) by adding new Katas or improving the parser.
*   Dive deeper into the project's vision on the [Roadmap](/Roadmap).
