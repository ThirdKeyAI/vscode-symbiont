# Symbiont — VS Code

Syntax highlighting for the **Symbiont** (`.symbi`) agent DSL. Part of the [ThirdKey trust stack](https://github.com/ThirdKeyAI/Symbiont).

## Features

- Syntax highlighting for `.symbi` and `.dsl` files
- Bracket matching, auto-closing, and comment toggling
- Recognizes Symbiont keywords (`agent`, `policy`, `function`, `schedule`, `channel`, `memory`, `webhook`, `metadata`, `capabilities`, `with`)
- Highlights policy actions (`allow`, `deny`, `require`, `audit`) and control flow (`if`, `else`, `for`, `match`, `try`, `catch`, `let`, `return`, `not`)
- Strings, numbers (with `_` separators), duration literals, vault URLs (`vault://...`), comments (both `//` and `#` styles)
- Operators (`==`, `!=`, `<=`, `>=`, `=>`, `->`, `&&`, `||`, compound assignment)

A future release will integrate the [tree-sitter-symbiont](https://github.com/ThirdKeyAI/tree-sitter-symbiont) grammar for richer semantic highlighting.

## Install

From the marketplace, search for **Symbiont** or run:

```
ext install thirdkey.vscode-symbiont
```

Alternatively, download the `.vsix` from the [latest GitHub release](https://github.com/ThirdKeyAI/vscode-symbiont/releases/latest) and install via:

```
code --install-extension vscode-symbiont-<version>.vsix
```

## License

Apache-2.0.
