# Computer_Graphic: documentation

This repository holds two C++ OpenGL programs for a university computer graphics lab assignment: a Bangladesh Tribute Scene with hand-written DDA, Bresenham and Midpoint Circle algorithms, and a Simple Village Scenery with OpenGL built-in primitives. Shell and Python tools build the screenshots and the report from the sources.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `b7402fb` | whole repository. Migrated from the 2026-12-05 layout: arc42 and the ADRs moved to the numbered folders, the C4 model and the Docs as Code guide added, the RTM rewritten. |
