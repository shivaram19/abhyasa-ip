# How to navigate this repo

This repo is organized like a filing cabinet. Every folder has a number prefix so it sorts in reading order.

## The map

```
abhyasa-ip/
├── 00-start-here/         ← you are here
│   ├── what-is-this.md
│   ├── how-to-navigate.md
│   └── glossary.md
│
├── 10-product/            ← product definition and pitch
│   ├── product-brief.md
│   ├── design-principles.md
│   └── principal-pitch.md
│
├── 20-research/           ← all market and technical research
│   ├── INDEX.md           ← start here for research
│   ├── research-report-001-*.md
│   ├── research-report-002-*.md
│   └── notes/             ← shorter research notes (BFS, DFS, etc.)
│
├── 30-decisions/          ← architecture and design decisions
│   ├── INDEX.md           ← start here for decisions
│   ├── adrs/              ← Architecture Decision Records
│   ├── decisions/         ← shorter implementation decisions
│   └── principles/        ← research-first covenant
│
├── 40-pull-requests/      ← archive of PRs raised on OpenMAIC
│   ├── INDEX.md
│   ├── pr-739-thu-omr-loop.md
│   └── pr-001-fork-engine-demo.md
│
├── 50-engine-code/        ← runnable adaptive engine demo
│   ├── README.md          ← how to run it
│   ├── lib/
│   ├── app/
│   └── components/
│
└── 90-other-projects/     ← unrelated authored work
    └── thijs-website/
```

## Recommended reading paths

### Path 1: "I want the 5-minute pitch"

1. [`10-product/principal-pitch.md`](../10-product/principal-pitch.md)
2. [`10-product/product-brief.md`](../10-product/product-brief.md)

### Path 2: "I want to understand the technology"

1. [`30-decisions/adrs/ADR-001-adaptive-engine-with-omr-loop.md`](../30-decisions/adrs/ADR-001-adaptive-engine-with-omr-loop.md)
2. [`20-research/research-report-001-dr-math-adaptive-engine.md`](../20-research/research-report-001-dr-math-adaptive-engine.md)
3. [`50-engine-code/README.md`](../50-engine-code/README.md)

### Path 3: "I want to see what we shipped"

1. [`40-pull-requests/INDEX.md`](../40-pull-requests/INDEX.md)
2. [`50-engine-code/README.md`](../50-engine-code/README.md)
