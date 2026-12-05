# Architecture Decision Records

This folder records the significant technical decisions of Computer_Graphic in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-06 |
| [0002](0002-cpp-opengl-glut-for-graphics.md) | Use C++ with OpenGL and GLUT | accepted | 2026-11-18 |
| [0003](0003-hand-written-line-and-circle-algorithms.md) | Write the DDA, Bresenham and Midpoint Circle algorithms by hand for Problem 1 | accepted | 2026-11-18 |
| [0004](0004-opengl-builtin-primitives-for-village-scene.md) | Use OpenGL built-in primitives for the village scene | accepted | 2026-11-18 |
| [0005](0005-screenshot-capture-harness.md) | Capture screenshots with a harness that includes the scene file | accepted | 2026-11-18 |
| [0006](0006-generate-report-from-sources.md) | Generate the report from the source files and the console output | accepted | 2026-11-18 |
| [0007](0007-shell-script-build-without-build-system.md) | Build with a shell script and the plain C++ compiler, without a build system | accepted | 2026-11-18 |

The dates of ADR-0002 to ADR-0007 are the date of the first commit that contains the evidence. The decisions may be older. The records were reconstructed from the code, so the original reasoning is not in the repository. Points marked (inferred) in each record are reconstructed.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Never reuse a number.
2. Fill it in with `status: proposed`, and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged. Add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
