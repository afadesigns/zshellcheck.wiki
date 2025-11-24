# Comparison to ShellCheck

**ZShellCheck** stands apart from `ShellCheck` by providing **native and comprehensive static analysis specifically for Zsh scripts**. While `ShellCheck` is an invaluable tool for POSIX shell (sh/bash) scripts, it has inherent limitations when analyzing the advanced and unique features of Zsh.

## Why ZShellCheck?

| Feature / Aspect | ShellCheck (for Zsh) | ZShellCheck (Native Zsh) |
| :--- | :--- | :--- |
| **Primary Focus** | POSIX sh, Bash | **Zsh-Specific Syntax & Semantics** |
| **Advanced Features** | Limited understanding of Zsh arrays, associative arrays, complex expansions, arithmetic contexts. | **Full parsing and deep understanding of Zsh constructs:** `[[...]]`, `((...))`, `${param:modifier}`, arrays, associative arrays, functions, and more. |
| **Error/Warning Accuracy** | May produce false positives or miss Zsh-specific issues due to generic shell parsing. | **Designed for Zsh:** Provides precise diagnostics tailored to Zsh idioms and pitfalls. |
| **Future Capabilities** | Not designed for Zsh-specific auto-fixes or formatting. | **Roadmap includes intelligent auto-fixes, advanced Zsh formatting, and deeper semantic analysis.** |
| **Performance/Reliability** | Relies on generalized shell parsing logic. | Leverages a custom, robust parser built specifically for Zsh's grammar, ensuring reliable analysis. |
| **Community & Ecosystem** | Broad shell community. | Dedicated to the Zsh community, fostering specific best practices. |

## Key Differentiators

*   **Native Zsh Syntax Support**: ZShellCheck fully understands complex Zsh features that `ShellCheck` may misinterpret or ignore, such as advanced parameter expansions (e.g., `${var:#pattern}`), associative array manipulation, and specific function definition syntaxes.
*   **Targeted Diagnostics**: Warnings and suggestions from ZShellCheck are always relevant to Zsh's behavior, helping developers write more idiomatic, performant, and portable Zsh scripts.
*   **Comprehensive Suite (Beyond Linting)**: Our vision for ZShellCheck extends beyond just reporting issues. We aim to integrate:
    *   **Automated Fixes**: Intelligent suggestions and automatic application of common fixes.
    *   **Code Formatting**: A dedicated Zsh formatter to ensure consistent code style across projects.
    *   **Advanced Analysis**: Deeper insights into control flow, variable scoping, and potential runtime issues specific to Zsh.

By choosing ZShellCheck, Zsh developers gain a powerful ally dedicated to elevating the quality, maintainability, and efficiency of their shell scripts within the rich Zsh ecosystem.
