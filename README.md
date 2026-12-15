# cc-codemaps

> **Moved:** `update-codemaps` now lives in [`STRML/agent-skills/skills/update-codemaps`](https://github.com/STRML/agent-skills/tree/main/skills/update-codemaps). This repo is archived.

Agent-first architecture codemap generator for Claude Code, Antigravity (`agy`), Codex, and OMP. Generates compact, verified maps in `codemaps/` so coding agents find the right files, seams, and invariants on turn 1 instead of blindly grepping the codebase.

## Install

**Claude Code plugin:**
```bash
claude plugin add STRML/cc-codemaps
```

**Cross-harness skill (Antigravity / Codex / OMP):**
```bash
ln -s /path/to/cc-codemaps/skills/update-codemaps ~/.agents/skills/update-codemaps
```

## Usage

```
/update-codemaps
```

- **Incremental by default:** reads `Base commit: <sha>` from `codemaps/architecture.md`, diffs `<sha>..HEAD`, and refreshes only the affected subsystem maps.
- **Auto-detects languages** from `CLAUDE.md`/`AGENTS.md`, `README.md`, or build markers (`package.json`, `Cargo.toml`, `go.mod`, `platformio.ini`, `pyproject.toml`, `Package.swift`, `project.yml`, etc.).
- **Self-verifies** every cited path on disk and enforces hard size budgets before finishing.

## Design principles

- **Hard budgets:** `architecture.md` <= 120 lines (~5 KB), subsystem maps <= 180 lines (~8 KB), total `codemaps/` <= 40 KB (80 KB for monorepos).
- **Task-first routing:** `architecture.md` opens with exact build/test commands, a `Task -> file::Symbol` routing table, and a `Codemaps Index` with line/KB sizes so agents read only the 1 subsystem map they need.
- **Explicit freshness:** every map stamps `Generated: YYYY-MM-DD | Base commit: <short-sha>` so agents and staleness hooks know whether a map is current.
- **Symbol anchors over brittle line numbers:** cites `path/file.ext::Symbol` instead of raw line numbers that rot on every commit.
- **Safe:** never overwrites hand-curated rules in `CLAUDE.md` or `README.md` without approval; outputs a 4-line discovery pointer snippet when missing.
- **Optional Graphify companion:** runs `graphify update . --max-workers 1` on real code repos (skipping doc/shell repos).

## Supported languages

TypeScript/JavaScript, C/C++ (including embedded/firmware), Python, Rust, Go, PHP, Java/Kotlin, Ruby, Swift, C#/.NET, Lua. Adding a language is one markdown file in `skills/update-codemaps/references/`.

## License

MIT
