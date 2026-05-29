# cc-codemaps

A Claude Code plugin that generates token-lean architecture maps for any codebase. Maps load into context at session start, giving Claude accurate structural knowledge without burning tokens on full file reads.

## Install

```bash
claude plugin marketplace add STRML/cc-codemaps
claude plugin install cc-codemaps@cc-codemaps
```

Restart Claude Code (plugins load at session start) and the `update-codemaps` skill becomes available.

## Usage

```
/update-codemaps
```

`update-codemaps` is a user-invocable skill: run the command above, or just ask Claude to "update the codemaps". It auto-detects your project's language from `CLAUDE.md`, `README.md`, or build system markers (`package.json`, `Cargo.toml`, `go.mod`, `platformio.ini`, `pyproject.toml`), then loads language-specific guidance and generates maps into `codemaps/`.

## What it generates

| File | When |
|------|------|
| `architecture.md` | Always. System overview, module graph, build envs, data flow |
| `backend.md` / `firmware.md` | Per-module breakdown with key functions/classes |
| `frontend.md` | Only for projects with a frontend |
| `data.md` | Core types, schemas, constants, config objects |
| `integrations.md` | External APIs, third-party SDKs |
| `workers.md` | Background jobs, queues, cron tasks |

Files that don't apply are skipped. Stale files are pruned.

## Supported languages

- TypeScript / JavaScript
- C / C++ (including embedded/firmware)
- Python
- Rust
- Go
- PHP (WordPress/WooCommerce, Laravel, Symfony)
- Java / Kotlin (Spring Boot, Android, Quarkus)
- Ruby (Rails, Sinatra)
- Swift (SwiftUI, UIKit, SPM, Vapor)
- C# / .NET (ASP.NET Core, Blazor, MAUI)
- Lua (Hammerspoon, Neovim, LOVE2D)

Each language has a reference file with discovery tools, what-to-capture guidance, and codemap file suggestions. Adding a new language is one markdown file in `skills/update-codemaps/references/`.

## Design principles

- **Token-lean**: tables, code blocks, ASCII diagrams. No filler prose. Target under 200 lines per file.
- **Accuracy over coverage**: only documents what was verified by reading code.
- **Fully generated**: codemaps are overwritten on each run. Project-specific notes belong in `CLAUDE.md`.
- **Safe**: never modifies `CLAUDE.md` or `README.md` without explicit user approval.

## License

MIT
