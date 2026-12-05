# 1. Introduction and goals

This section says what the suite does, what matters most to its readers, and who they are.

## Purpose

The repository holds the code for a university computer graphics lab assignment. It has two 2D scenes, each in one window:

- **Problem 1, Bangladesh Tribute Scene**: a flag, a Shaheed Minar, a footpath, clouds and flowers. Every line and circle is drawn by the DDA, Bresenham or Midpoint Circle algorithm, written by hand.
- **Problem 2, Simple Village Scenery**: a sky, a sun, clouds, mountains, two houses, a tree, a river, a boat and birds. Every shape uses OpenGL built-in primitives.

The repository also has tools that build the programs, save screenshots and generate a report with source listings, screenshots and sample output.

## Requirements overview

The full list of requirements, with their design, code, tests and status, is in the [requirements traceability matrix](../05-rtm/README.md). The key features are:

- Two standalone C++ programs, one source file each (FR-14, FR-16).
- Problem 1 draws the flag, the Minar and the extra elements with hand-written algorithms (FR-01 to FR-07, NFR-01, NFR-06).
- Problem 2 draws the village with OpenGL built-in primitives (FR-09 to FR-14).
- Problem 1 prints the first five plotted points of several algorithm runs to the console (FR-08).
- Screenshots, console output and a report are rebuilt from the code by scripts (FR-15, NFR-05).

## Quality goals

The goals are ordered by importance for this repository. ISO 25010 names are used.

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Functional suitability: every required element of both scenes is drawn, in one window, with the required algorithm or primitive | The assignment lists the parts and the algorithm rules. The RTM rows FR-01 to FR-16 cite the brief. |
| 2 | Maintainability (analysability): the algorithm behind each drawn part is easy to find in the code and in the output | The brief asks for each straight edge to be labelled as DDA or Bresenham, and each arc as Midpoint Circle (NFR-02). The console output shows the decision parameters (NFR-06). |
| 3 | Maintainability (simplicity): each program is one file with no third-party code and no build system (inferred) | The source layout and [ADR-0007](../04-adr/0007-shell-script-build-without-build-system.md) show this choice. No NFR row covers it yet. |
| 4 | Reliability (reproducibility): screenshots, console output and the report can be rebuilt with the tools in `tools/` | NFR-05, which is partial: the report script keeps fixed coordinates. |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Developer (the repository owner, a student author) | Builds and submits both scenes and the report. |
| Course instructor (inferred) | Marks the work against the assignment document. |
| Viewer (a reader of the public repository) | Reads the code and the report as a worked example. |
| Maintainer (future) | Changes the scenes or the tools without breaking the report. |

**Evidence:** `README.md`, `Assignment Problems and Instructions. (1).pdf`, `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
