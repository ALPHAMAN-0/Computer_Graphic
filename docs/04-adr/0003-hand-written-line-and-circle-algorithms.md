---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Write the DDA, Bresenham and Midpoint Circle algorithms by hand for Problem 1

## Context and Problem Statement

The Problem 1 brief allows only the DDA line algorithm, the Bresenham line algorithm and the Midpoint Circle algorithm for lines and circles. Built-in line and circle functions are not allowed. The only permitted drawing call is a single-pixel plot. Every straight edge must be labelled as DDA or Bresenham, every arc must use Midpoint Circle, and the report must show sample points of each run. How should Problem 1 draw its lines and circles?

## Decision Drivers

* The brief forbids built-in line and circle functions for Problem 1
* Each algorithm must be used and labelled in the scene
* The report needs the first plotted points of each run

## Considered Options

* Hand-written DDA, Bresenham and Midpoint Circle, all plotting through one pixel function
* `glBegin(GL_LINES)` and `glVertex2f()` for lines
* A sin and cos polygon for circles
* A third-party rasteriser library

## Decision Outcome

Chosen option: "Hand-written DDA, Bresenham and Midpoint Circle, all plotting through one pixel function", because the brief forbids the built-in calls and requires each algorithm to be shown.

We implement `ddaLine()`, `bresenhamLine()` and `midpointCircle()` in `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`. All of them plot through one function, `putPixel()`, which draws one `GL_POINTS` vertex. Filled shapes use horizontal Bresenham scan-lines.

### Consequences

* Good, because the algorithms are visible in the code, and the decision parameters are printed for the report (`Report/problem1_console_output.txt`).
* Good, because the algorithm used for each part is labelled in the comment block at the top of the file and at each draw call.
* Bad, because each pixel is a separate `glBegin()` and `glEnd()` pair. This is slow for large scenes, but the window is only 1000 by 600 pixels.
* Bad, because filled shapes are drawn line by line, which is slower than a built-in fill (inferred).

### Confirmation

The only `glBegin()` in the Problem 1 source is inside `putPixel()`, and it uses `GL_POINTS`. A reader can check this by reading the file. No automated test checks it (see [RTM](../05-rtm/README.md), NFR-01).

## Pros and Cons of the Options

### `glBegin(GL_LINES)` and `glVertex2f()` for lines

* Good, because it needs less code and is fast.
* Bad, because it breaks the brief, which forbids built-in line functions for Problem 1.

### A sin and cos polygon for circles

* Good, because it is simple to write.
* Bad, because it breaks the brief, which requires Midpoint Circle for every circle and arc.

### A third-party rasteriser library

* Good, because the code is tested by its authors.
* Bad, because it adds a dependency, and the course asks students to write the algorithms (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Report/problem1_console_output.txt`. The date is the first commit that contains the evidence (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: `tools/make_report.py` checks the first sample pixel of four logged line runs against fixed coordinates. A change to the geometry of those runs stops the report script until its constants are updated, see [ADR-0006](0006-generate-report-from-sources.md).
