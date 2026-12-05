# 2. arc42: the architecture

This folder describes the architecture of Computer_Graphic with the [arc42](https://arc42.org) template, one file per section. The repository is a small set of 2D OpenGL programs for a computer graphics course. It has two standalone C++ scenes, one screenshot harness, a build script and a report generator. The first scene draws a Bangladesh flag and a Shaheed Minar with hand-written DDA, Bresenham and Midpoint Circle algorithms. The second scene draws a village with OpenGL built-in primitives. A Bash script builds the screenshots, and a Python script builds the report.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The two scenes, the tools, four quality goals and the roles of the readers. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | OpenGL and GLUT with fixed-function calls, a 1000 by 600 window, the algorithm rules, and the Python and LibreOffice tools. |
| 3 | [Context and scope](03-context-and-scope.md) | A course assignment with no network. The interfaces are OpenGL, the C++ compiler, Pillow, python-docx and LibreOffice. |
| 4 | [Solution strategy](04-solution-strategy.md) | Hand-written algorithms in Problem 1, built-in primitives in Problem 2, and tools that rebuild the screenshots and the report. |
| 5 | [Building block view](05-building-block-view.md) | The two scenes, the harness, the build script, the report generator, and their functions. |
| 6 | [Runtime view](06-runtime-view.md) | The first frame of each scene, and the rebuild of the screenshots and the report. |
| 7 | [Deployment view](07-deployment-view.md) | No deployment. Each user builds on a desktop. One environment variable, `SHOT`. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | The pixel model, the drawing order, console logging, error handling and testing. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The seven ADRs, with status and date. |
| 10 | [Quality requirements](10-quality-requirements.md) | Six quality scenarios, each with a measure or a visual check. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Ten risks, from the personal name in the report script to the missing tests. |
| 12 | [Glossary](12-glossary.md) | Algorithm, OpenGL and report terms used in this repository. |

## Quick tour

For a 10-minute overview, read section 1 (what the suite is), section 3 (its context), section 4 (the main choices) and section 5 (the building blocks). The diagrams are in the [C4 model](../03-c4-model/README.md).

The requirements, their status and their code are in the [requirements traceability matrix](../05-rtm/README.md).
