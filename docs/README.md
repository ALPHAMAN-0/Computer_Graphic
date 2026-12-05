# Computer_Graphic documentation

This folder documents the OpenGL exercises in this repository. The repository holds two C++ programs, one for each assignment problem, and a few tools that build screenshots and the report. See the [architecture index](architecture/README.md) for the full picture.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, in 12 sections |
| [adr/](adr/README.md) | Architecture Decision Records and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): each requirement, its design, code and verification |

## Docs as code

These rules apply to every change in this repository.

- Docs live in the repository, next to the code they describe.
- Docs are Markdown. Diagrams use Mermaid, so they render on GitHub.
- A change to the code and the docs that describe it go in the same pull request.
- A new architectural decision gets a new ADR in `docs/adr/`. Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the RTM.
- Paths written in backticks in these docs must exist in the repository.
