# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**ac** (Amanuensis Console) is a Rust CLI tool that manages fiction projects as knowledge graphs stored in plain markdown files with YAML frontmatter. It files, classifies, indexes, and queries a fictional world so an author can focus on writing it.

Status: Early development — the Rust implementation is being built alongside [the novel that drives its design](https://github.com/oubiwann/alternating-current).

## Commands

```bash
make build          # Build debug binary to ./bin/ac
make build-release  # Build optimized release binary
make test           # Run all workspace tests (cargo test --workspace)
make lint           # Run clippy (warnings as errors) + format check
make format         # Format all code with rustfmt
make coverage       # Terminal coverage report (cargo llvm-cov)
make coverage-html  # HTML report at target/llvm-cov/html/index.html
make check          # build + lint + test
make check-all      # build + lint + coverage
make check-tools    # Verify required tools are installed
```

Single test:
```bash
cargo test --lib module::test_name -- --exact
cargo test --test integration_test_name -- --exact
```

Required tools: `rustc`, `cargo`, `rustfmt`, `clippy`, `cargo llvm-cov`, `git`.

## Rust Guidelines

Before writing Rust code, load the skill and guides from `assets/ai/ai-rust/`:
- `assets/ai/ai-rust/skills/claude/SKILL.md` — advanced Rust programming skill (load this first)
- `assets/ai/ai-rust/guides/11-anti-patterns.md` — check every anti-pattern before submitting
- `assets/ai/CLAUDE-CODE-COVERAGE.md` — comprehensive test coverage guide

> `assets/ai/ai-rust` may be a symlink; verify with a symlink check before concluding it's absent. If truly missing, clone it: `git clone https://github.com/oxur/ai-rust assets/ai/ai-rust`

**Test naming convention:** `test_<fn>_<scenario>_<expectation>`

**Coverage requirement:** ≥95% line coverage (non-negotiable). `make coverage` to verify.

## Architecture

### Domain model

ac models a fiction project as a **knowledge graph** where:
- **Nodes** are markdown files with YAML frontmatter (14 types: Character, Location, Event, Scene, Chapter, Act/Part/Book, Plotline, Era, Faction, Species, Culture, Technology, Item, Religion, Language)
- **Edges** are `[[wikilinks]]` — 22 typed relationship types
- Every node carries dual-timeline anchoring (in-world date + narrative position), a maturity stage, canon confidence, and extensible `custom_attributes`/`tags`

### Maturity pipeline

Nodes progress through 11 stages (not all stages are valid for all node types):
```
spark → raw-research → research-synthesis → worldbuilding-sketch →
worldbuilding-detail → plot-outline → character-sketch →
ready-for-inclusion → draft-chapter → revised-chapter → final-chapter
```

### Filesystem layout (managed project)

```
my-novel/
├── manuscript/      # Narrative order (acts → chapters → scenes)
├── world/           # Characters, locations, factions, etc.
├── timeline/        # Eras and events
├── plot/            # Plotlines and arcs
├── research/        # Notes and sources
└── .ac/             # Tool state: indices, config (rebuildable cache)
```

### Key dependencies

- `clap` — CLI argument parsing
- `Fabryk` — graph DB, full-text search, vector DB, and MCP server

### AI-friendly design

Every command supports `--format json`. `--classify` returns filing suggestions without committing. `--where` filters enable batch operations. Exit codes are meaningful.

## Design docs

Design documents live in `crates/design/docs/`. View them with `odm show <number>` (configured via `odm.toml` — `docs_directory = "./crates/design/docs"`, `dev_directory = "./crates/design/dev"`). Read relevant design docs before starting significant work.
