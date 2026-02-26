# ac — the Amanuensis Console

*A CLI scribe for fiction projects. It files, classifies, indexes, and queries your world so you can focus on writing it.*

---

**ac** manages fiction projects as knowledge graphs stored in plain markdown files. Every character, location, scene, event, faction, and worldbuilding note is a markdown file with YAML frontmatter. Every relationship is a `[[wikilink]]`. The tool creates, files, classifies, tracks, queries, and validates — so you don't have to hold it all in your head.

Built in Rust. Built for the terminal. Built for authors who think in text files and version control.

## What it does

- **Files** new content into the right place with the right metadata — like a paralegal who actually knows your world
- **Tracks maturity** from first spark through final chapter, across every node type in your project
- **Queries** a knowledge graph of your entire fictional universe — characters, locations, events, factions, timelines, and how they all connect
- **Searches** full-text and semantic across everything you've written
- **Validates continuity** — flags contradictions, impossible timelines, and characters who know things they shouldn't

## Quick taste

```bash
ac init ./my-novel
cd my-novel

# File a character
ac file ~/notes/elena.md --type character --name "Elena Vareth" --status spark

# Promote through the pipeline
ac promote elena-vareth --to character-sketch

# Set metadata
ac set elena-vareth --field role=protagonist --field importance=1

# See where everything stands
ac status

# Search across the whole project
ac search "memory transformer"

# Show everything connected to a character
ac related elena-vareth
```

## The schema

ac implements a [unified metadata schema for fiction knowledge graphs](docs/schema.md) — 14 node types, 22 typed relationship edges, and a maturity pipeline drawn from the best ideas in Aeon Timeline, Campfire, World Anvil, Obsidian, and Plottr. The schema is opinionated about structure but flexible about content: every node carries extensible `custom_attributes` and freeform `tags` alongside its typed fields.

Node types: **Character** · **Location** · **Event** · **Scene** · **Chapter** · **Act/Part/Book** · **Plotline** · **Era** · **Faction** · **Species** · **Culture** · **Technology** · **Item** · **Religion** · **Language**

Every node supports dual-timeline anchoring (in-world chronological date + narrative position), a maturity status, canon confidence, and typed edges to any other node.

## The maturity pipeline

Every piece of your project moves through a pipeline:

```
spark → raw-research → research-synthesis → worldbuilding-sketch →
worldbuilding-detail → plot-outline → character-sketch →
ready-for-inclusion → draft-chapter → revised-chapter → final-chapter
```

Not every node type uses every stage. A location won't hit `draft-chapter`. A research note tops out at `research-synthesis`. The tool knows which stages are valid for which types, enforces transitions, and tracks history.

`ac status` shows you the whole picture at a glance — what's where, what's lagging, and where your worldbuilding hasn't caught up with your manuscript.

## The filesystem is the database

```
my-novel/
├── manuscript/          # Narrative order
│   ├── act-1/
│   │   ├── chapter-01/
│   │   │   ├── scene-01.md
│   │   │   └── ...
│   │   └── ...
│   └── ...
├── world/               # Worldbuilding
│   ├── characters/
│   ├── locations/
│   ├── factions/
│   └── ...
├── timeline/            # Chronological order
│   ├── eras/
│   └── events/
├── plot/                # Plotlines and arcs
├── research/            # Notes and sources
└── .ac/                 # Tool state (indices, config)
```

Every node is a markdown file. Every edge is a wikilink. Indices are rebuildable caches. You can `grep` your world, `git diff` your canon, and read your knowledge graph in any text editor.

## AI-friendly by design

ac is built to be operated by both humans and AI coding agents. Every command supports `--format json` for machine-readable output. The `--classify` flag returns filing suggestions without committing. Batch operations work via `--where` filters. Exit codes are meaningful.

Your AI collaborator files the documents. You write the story. The current alternates.

## Built on

- [Rust](https://www.rust-lang.org/) — because life's too short for slow tools
- [clap](https://github.com/clap-rs/clap) — CLI argument parsing
- [Fabryk](https://github.com/oxur/ecl?tab=readme-ov-file#architecture-overview) — Data management (graph DB, FTS, vector DB) and MCP server + tooling

## Status

Early development. The tool is being built alongside [a novel that needs it](https://github.com/oubiwann/alternating-current).

## License

Apache-2.0 / MIT dual license.

---

*an amanuensis (n.) — a person employed to write what another dictates, or to copy manuscripts. From Latin,* a manu *— "by hand."*
