---
status: accepted
date: 2026-12-06
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The design choices of this repository are visible only in the code: in the comment block at the top of each scene file, in the build script and in the report text. Nothing records why a choice was made, so a later change could undo a deliberate choice without anyone noticing. How should decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* Records must stay in the repository, next to the code they describe
* Records must be plain text that a reviewer can read in a diff
* Each record must show the options that were considered, not only the result

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records the options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new readers can see why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that changes the architecture includes a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to each one.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because it is short: title, status, context, decision and consequences.
* Bad, because it has no standard place for the options that were considered (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and can drift from it (inferred).

### No written records

* Good, because it needs no extra work.
* Bad, because the reasons behind the design are lost (inferred).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. Decisions made before this record were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06, see the [ADR index](README.md). MADR: https://adr.github.io/madr/
