# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The repository holds two OpenGL programs and a few tools. Their design choices are visible only in the code, in comments at the top of each source file, and in the report text. A reader who wants to know why a choice was made has to read all of them. Future changes could undo a choice without anyone noticing that it was deliberate.

## Decision
We record architecture decisions as short Architecture Decision Records (ADRs) in `docs/adr/`. We use the Nygard format from adr.github.io, with the template in [template.md](template.md). The index is [README.md](README.md).

## Alternatives Considered
### Alternative 1: Keep decisions in comments inside the source files
- **Pros**: Decisions sit next to the code they explain. No extra files.
- **Cons**: Comments do not cover tools or the report pipeline. Decisions are hard to find and compare.
- **Why not**: (inferred) Several decisions span more than one file, such as the screenshot harness and the report generator.

### Alternative 2: Keep decisions in a single design document
- **Pros**: One place to read everything.
- **Cons**: A long document goes stale. It is hard to see which decision is current.
- **Why not**: (inferred) One file per decision makes each choice easy to supersede without rewriting the others.

## Consequences
### Positive
- Each design choice has a number, a date (when known) and a status.
- A later change can supersede an ADR without editing the original.

### Negative
- Every new decision needs one more file to write and review.

### Risks
- Dates are unknown for most of the backfilled ADRs, so the order of decisions is only partly known.
