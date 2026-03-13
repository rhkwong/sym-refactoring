---
name: refactor-setup
description: Detect refactoring readiness, surface code smell candidates, and fix tooling gaps.
allowed-tools: Read, Glob, Grep, Bash, Write, Edit
user-invocable: true
agent-invocable: true
model: sonnet
---

# Refactor Setup Wizard

Execute all three phases in order.

## Phase 1 — Detect

Scan the project to assess refactoring readiness. Do NOT modify any files.

### 1a — Detect language and framework

Check for these manifest files (stop at first match per language):

| File | Language |
|------|----------|
| `package.json` | JavaScript / TypeScript |
| `pyproject.toml`, `setup.py`, `setup.cfg` | Python |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `pom.xml`, `build.gradle`, `build.gradle.kts` | Java / Kotlin |
| `Gemfile` | Ruby |
| `mix.exs` | Elixir |

### 1b — Detect test infrastructure

Check whether tests exist (do not repeat full tdd-setup analysis — just confirm presence):

- Test runner installed (check dependencies or built-in)
- At least one test file exists
- Test script or command available

Record as present or absent.

### 1c — Detect linter

Search for installed linters based on the detected language:

| Language | Check for |
|----------|-----------|
| JS/TS | `eslint` in devDependencies; `.eslintrc*` or `eslint.config.*` file |
| Python | `ruff`, `flake8`, `pylint` in dependencies or config files |
| Go | `golangci-lint` config (`.golangci.yml`) or presence in Makefile |
| Rust | `clippy` (built-in via `cargo clippy`) — always present |
| Java/Kotlin | `checkstyle`, `spotbugs`, `ktlint` in build files |
| Ruby | `rubocop` in Gemfile or `.rubocop.yml` |
| Elixir | `credo` in mix.exs |

### 1d — Detect formatter

| Language | Check for |
|----------|-----------|
| JS/TS | `prettier` in devDependencies; `.prettierrc*` file |
| Python | `ruff format`, `black`, `autopep8` in dependencies or config |
| Go | Built-in (`gofmt` / `goimports`) — always present |
| Rust | Built-in (`rustfmt`) — always present |
| Java/Kotlin | `google-java-format`, `ktfmt`, `spotless` in build files |
| Ruby | `rubocop` (doubles as formatter) |
| Elixir | Built-in (`mix format`) — always present |

### 1e — Detect type checking

| Language | Check for |
|----------|-----------|
| JS/TS | `tsconfig.json` exists; check if `strict` is `true` |
| Python | `mypy`, `pyright`, or `pytype` in dependencies; config in `pyproject.toml` or `mypy.ini` |
| Go | Built-in — always present |
| Rust | Built-in — always present |
| Java/Kotlin | Built-in — always present |
| Ruby | `sorbet` or `steep` in Gemfile |
| Elixir | `dialyxir` in mix.exs |

### 1f — Check version control hygiene

Run `git status --porcelain` to detect uncommitted changes. Record:
- Clean worktree (no output)
- Dirty worktree (list count of modified/untracked files)

### 1g — Scan for code smell candidates

Perform a quick heuristic scan across source files (exclude `node_modules`, `vendor`, `dist`, `build`, `.git`, test files):

| Signal | Threshold | How to detect |
|--------|-----------|---------------|
| Long file | > 300 lines | Line count |
| Long function | > 50 lines | Grep for function/method declarations and measure span |
| Deep nesting | 3+ indent levels | Grep for lines with 4+ leading tab/indent blocks |
| High import count | > 10 imports | Count import/require statements per file |
| Large parameter list | > 4 params | Grep for function signatures with 5+ commas |

Collect the top 5 files ranked by number of signals triggered. For each candidate, note which signals fired.

## Phase 2 — Report

Print two sections:

### Readiness Table

```
## Refactoring Readiness Report

| Check              | Status | Detail                          |
|--------------------|--------|---------------------------------|
| Language           | ✓ / ✗  | <detected language>             |
| Tests              | ✓ / ✗  | <runner + count, or "none">     |
| Linter             | ✓ / ✗  | <tool name or "none">           |
| Formatter          | ✓ / ✗  | <tool name or "none">           |
| Type checking      | ✓ / ✗  | <tool + strict status or "none">|
| Clean worktree     | ✓ / ✗  | <clean or N uncommitted files>  |
```

### Top Refactoring Candidates

If code smell candidates were found, print a ranked list:

```
## Top Refactoring Candidates

| # | File               | Signals                              |
|---|--------------------|--------------------------------------|
| 1 | src/bigFile.ts     | long file (450 lines), long function |
| 2 | src/handler.ts     | deep nesting, high imports           |
| ...                                                            |
```

If no candidates were found, report: "No obvious code smell candidates detected."

### Recommendations

Apply this decision table:

| Condition | Recommendation |
|-----------|---------------|
| No tests | "Add tests before refactoring. Consider installing sym-tdd." |
| No linter | Suggest installing one appropriate for the language |
| No formatter | Suggest installing one appropriate for the language |
| No type checking (where applicable) | Suggest enabling or installing a type checker |
| Dirty worktree | "Commit or stash changes before refactoring." |
| Candidates found | "Start with the top candidate using the safe refactoring workflow." |
| All checks pass, no candidates | "Codebase is in good shape. Refactor as needed following `.claude/docs/refactoring/SAFE_REFACTORING.md`." |

## Phase 3 — Act

**STOP and ask the user for approval before making any changes.**

Present the list of proposed actions and wait for confirmation. Only proceed with actions the user approves.

Possible actions (apply only those relevant to detected gaps):

| Gap | Action |
|-----|--------|
| No linter | Print install command (e.g., `npm install -D eslint`) — do NOT run it automatically |
| No formatter | Print install command (e.g., `npm install -D prettier`) — do NOT run it automatically |
| No type checking | Suggest enabling strict mode in tsconfig.json or print install command for type checker |
| Dirty worktree | Print `git stash` or `git add -A && git commit` — do NOT run automatically |
| Top candidate identified | Offer to open the #1 candidate file and begin the safe refactoring workflow from `.claude/docs/refactoring/SAFE_REFACTORING.md` (verify tests pass → make one small change → run tests → commit) |

After completing approved actions, output:

> **Next steps:** Follow `.claude/docs/refactoring/SAFE_REFACTORING.md` for the refactoring loop and `.claude/docs/refactoring/CODE_SMELLS.md` to identify further opportunities.
