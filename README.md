<div align="center">
  <h1>Djong Toolkit for VS Code</h1>
  <img src="https://img.shields.io/badge/VS%20Code-%3E%3D1.80-0284c7?style=flat-square" alt="VS Code >= 1.80" />
  <img src="https://img.shields.io/badge/Dependencies-0-16a34a?style=flat-square" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/License-MIT-334155?style=flat-square" alt="MIT License" />
  <br /><br />
  <strong>Unified VS Code extension for the entire Djong Ecosystem (all 6 web frameworks + DjongLang <code>.djong</code>).</strong>
  <br />
  <a href="https://sahabatservice.github.io/">Djong Ecosystem Portal</a> &middot;
  <a href="https://sahabatservice.github.io/DjongLang/">DjongLang Docs</a>
</div>

---

## Included Capabilities

- **DjongLang (`.djong`) Language Support:** TextMate grammar (`source.djong`), syntax highlighting for `let`/`mut`/`fn`/`struct`/`Ok`/`Err`/`Some`/`None`, comment toggling, and bracket auto-closing.
- **Cross-Language Snippets (`djong-app`):** Instant application scaffolding snippets for:
  - JavaScript (`DjongJS`)
  - Python (`DjongPY`)
  - PHP (`DjongPHP`)
  - C# (`DjongNET`)
  - Go (`DjongGO`)
  - Rust (`DjongRS`)

## Local Installation

```bash
# macOS / Linux
cp -r . ~/.vscode/extensions/djong-toolkit

# Windows (PowerShell)
Copy-Item -Recurse . "$HOME\.vscode\extensions\djong-toolkit"
```

Reload VS Code (`Developer: Reload Window`) to activate.

## License

MIT
