---
name: update-codemaps
description: "Generate or incrementally refresh token-lean architecture codemaps in codemaps/ so coding agents find files, seams, and invariants on turn 1 without grepping the whole repo. Use when codemaps/ is missing, stale (>5 commits or structural changes), or the user invokes /update-codemaps."
user_invocable: true
---

# Update Codemaps

Generate or incrementally update compact, agent-first architecture maps in `codemaps/`.

Codemaps do **not** auto-load magically: agents only read them when `codemaps/architecture.md` is tiny, fast to scan on turn 1, pointed to from the top of `CLAUDE.md`/`AGENTS.md`, and visibly fresh (`Base commit` matches recent `HEAD`).

## Hard Size Budgets

Every map must stay strictly under these caps (verify with `wc -l` and `du -ch codemaps/*.md`):

| Target | Cap | Purpose |
|--------|-----|---------|
| `codemaps/architecture.md` | **<= 120 lines (~5 KB)** | Always-read entry point: commands, task routing table, map index, high-level flow, key invariants |
| Each subsystem map (`<name>.md`) | **<= 180 lines (~8 KB)** | Loaded on demand only when editing that subsystem |
| Total `codemaps/` directory | **<= 40 KB** (<= 80 KB monorepo) | Prevents 200 KB dumps that agents skip |

If a map approaches its cap, cut leaf file inventories and boilerplate first - never compress the task routing table or invariants.

## Step 1: Check Mode (Incremental vs Full) & Detect Languages

1. Capture current short commit: `git rev-parse --short HEAD`.
2. **Incremental mode (default when `codemaps/architecture.md` already exists):**
   - Read the `Base commit: <sha>` header from `codemaps/architecture.md`.
   - If `<sha>` is a valid ancestor of `HEAD`, run `git diff --stat <sha>..HEAD` and `git diff --name-status <sha>..HEAD`.
   - Only re-scan and update the subsystem maps whose source paths changed (plus `architecture.md` if layout, commands, entry points, or invariants changed). Update `Generated` and `Base commit` on touched maps; leave untouched maps alone unless they violate size budgets or have dead paths.
   - If no `Base commit` header exists, or >40% of source files changed, run a full regeneration.
3. **Detect languages & structure:** read `CLAUDE.md`/`AGENTS.md` and `README.md`, falling back to build markers:

| Marker file | Language |
|-------------|----------|
| `package.json`, `tsconfig.json` | TypeScript/JavaScript |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `platformio.ini`, `CMakeLists.txt`, `Makefile` | C/C++ |
| `pyproject.toml`, `setup.py`, `requirements.txt` | Python |
| `composer.json`, `wp-content/` | PHP |
| `pom.xml`, `build.gradle`, `build.gradle.kts` | Java/Kotlin |
| `Gemfile`, `config.ru` | Ruby |
| `Package.swift`, `project.yml`, `*.xcodeproj` | Swift |
| `*.sln`, `*.csproj` | C# / .NET |
| `init.lua`, `*.rockspec` | Lua |

Load only the matching reference(s) from `references/` (`typescript.md`, `cpp.md`, `python.md`, `rust.md`, `golang.md`, `php.md`, `java.md`, `ruby.md`, `swift.md`, `csharp.md`, `lua.md`).

## Step 2: Choose Codemap Files (and Prune Stale Ones)

Create `codemaps/architecture.md` always, plus **only** the subsystem maps the repo genuinely needs (typically 2-5 files total). Prefer domain/subsystem names (`transport.md`, `terminal.md`, `chat.md`, `firmware.md`) over generic buckets when the repo has clear subsystems:

| File | When |
|------|------|
| `architecture.md` | Always. Commands, task router, subsystem index, system flow, load-bearing invariants |
| `<subsystem>.md` (or `backend.md` / `firmware.md`) | Subsystem internals: key types, state machines, wire protocols, hot paths |
| `frontend.md` / `ui.md` | UI view hierarchy, navigation, state stores |
| `data.md` | Core models, persistence schemas, wire types, config |
| `integrations.md` | External APIs, third-party SDKs, host helpers/plugins |

Delete any existing `codemaps/*.md` file whose subsystem no longer exists.

## Step 3: Scan Only Structural Signals

Use symbol overviews, build manifests, and directory trees (`tree`, `rg` on public types/routes/entry points). Do not read every file line-by-line; scan ~15-20 high-leverage files per map.

Tool fallbacks: if a language reference suggests optional AST tools (`ts-morph`, `madge`, `cargo modules`) that are not installed, fall back to `rg` and targeted reads. Never install tools or run commands that write extra files into the repo.

## Step 4: Write Agent-First Codemaps

Every file MUST start with this exact header so humans, agents, and staleness hooks can verify freshness in O(1):

```markdown
> Generated: YYYY-MM-DD | Base commit: <short-sha> | Token-lean codemap
```

### Required Layout for `codemaps/architecture.md` (<= 120 lines)

Put the highest-value agent answers at the **top** of the file:

1. **One-line summary:** What the repo builds, primary language(s)/runtime, and entry point(s).
2. **`## Commands`** (table, 3-6 rows): Exact build, test, lint, and run commands.
3. **`## Where to Edit`** (table, 6-12 rows): `Task / Symptom | Start Here (file::Symbol) | Subsystem Map`. This is the #1 section agents use to skip blind grepping.
4. **`## Codemaps Index`** (table): `File | Lines / KB | Read when...` covering every sibling map in `codemaps/`.
5. **`## System Flow`** (compact ASCII diagram, <= 25 lines): End-to-end data/control flow from entry to persistence/network/UI.
6. **`## Invariants & Seams`** (3-8 bullets): Load-bearing contracts, threading/actor boundaries, and non-obvious traps (`file::Symbol`).

### Rules for All Codemap Files

- **Token-lean:** Tables, code blocks, and tight ASCII diagrams. Zero filler prose ("This module is responsible for...").
- **Prefer `path/to/file.ext::Symbol` over brittle `:line` numbers** (line numbers rot on every commit; symbol names stay greppable).
- **Verified facts only:** Every file path, symbol name, env var, and default value must be verified from source.
- **Anti-bloat (explicitly exclude):**
  - Leaf-by-leaf listings of trivial helpers, tests, or generated files
  - Ephemeral issue/PR numbers or changelog prose (belongs in git log)
  - Hardcoded volatile counts ("74 tunables") that go stale on the next PR
  - Duplicating full rules already enforced in `CLAUDE.md`/`AGENTS.md`

## Step 5: Self-Verify (Mandatory Gate)

Before reporting completion, verify all generated/updated maps:

1. **Path check:** Every relative source path referenced in `codemaps/*.md` exists on disk (fix or drop any hallucinated/renamed path).
2. **Budget check:** Print `wc -l codemaps/*.md` and `du -ch codemaps/*.md`. Trim any file that exceeds its line cap (120 for `architecture.md`, 180 for subsystem maps).
3. **Index check:** Every `.md` file in `codemaps/` (besides `architecture.md`) appears in `architecture.md`'s `## Codemaps Index` with accurate line/KB numbers.
4. **Diff summary:** Show `git status --short codemaps/` and `git diff --stat codemaps/`.

## Step 6: Wire Agent Discovery in `CLAUDE.md` / `AGENTS.md`

Telemetry shows codemaps are read **2x-4x more often** when `CLAUDE.md`/`AGENTS.md` puts a pointer in the first 25 lines.

- Check whether the repo's `CLAUDE.md` or `AGENTS.md` links to `codemaps/architecture.md`.
- **Do NOT overwrite hand-curated prose in `CLAUDE.md` or `README.md` without approval.**
- If no pointer exists yet, output this exact ready-to-paste snippet for the top of `CLAUDE.md` / `AGENTS.md` (and list any redundant architecture sections that could be replaced by a link):

```markdown
## Codemaps
Before exploring or editing code, read `codemaps/architecture.md` first, then only the subsystem map matching your task. Refresh with `/update-codemaps` after structural changes.
```

## Step 7: Refresh Knowledge Graph (Code Repos Only)

If this is a **real code repo** (dense import/call edges in Swift, TS/JS, Python, Rust, Go, C/C++, PHP, Java, etc.) and `graphify` is installed:

- Skip doc/shell/config-only repos (AST graphs there produce markdown-heading noise; codemaps alone win).
- Ensure `.graphifyignore` excludes vendored/generated code and `docs/`, `codemaps/`, `*.md`.
- Run `graphify update . --max-workers 1` (AST-only, local, sandbox-safe, ~2-15 s, zero tokens). Never pass `--backend` on sensitive repos.
- If `graphify` is not installed, note it in one line and continue.
