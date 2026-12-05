# ADR-0003: Write the DDA, Bresenham and Midpoint Circle algorithms by hand for Problem 1

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no file in the repository is dated.

## Context
The Problem 1 brief allows only three ways to draw lines and circles: the DDA line algorithm, the Bresenham line algorithm and the Midpoint Circle algorithm. Built-in line and circle functions are not allowed. The only permitted drawing call is a single-pixel plot, `putpixel(x, y)` or an equivalent. Every straight edge must be labelled as DDA or Bresenham, and every arc must use Midpoint Circle. The report must show the first sample points of each run.

## Decision
We implement `ddaLine()`, `bresenhamLine()` and `midpointCircle()` in `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`. All of them plot through one function, `putPixel()`, which draws one `GL_POINTS` vertex. Filled shapes use horizontal Bresenham scan-lines.

## Alternatives Considered
### Alternative 1: Use `glBegin(GL_LINES)` and `glVertex2f()` for lines
- **Pros**: Less code. Fast.
- **Cons**: Breaks the brief, which forbids built-in line functions for Problem 1.
- **Why not**: The brief forbids it.

### Alternative 2: Use a sin and cos polygon for circles
- **Pros**: Simple to write. Matches the Problem 2 style.
- **Cons**: Breaks the brief, which requires Midpoint Circle for every circle and arc.
- **Why not**: The brief requires Midpoint Circle.

### Alternative 3: Use a third-party rasteriser library
- **Pros**: Tested code.
- **Cons**: Adds a dependency. The course asks students to write the algorithms.
- **Why not**: (inferred) The course goal is to show the algorithms, and the repository has no such dependency.

## Consequences
### Positive
- The algorithms are visible in the code and the decision parameters can be printed. The console output of the first frame shows them, see [06-runtime-view.md](../architecture/06-runtime-view.md).
- The algorithm used for each part is labelled in the comment block at the top of the file and next to each draw call.

### Negative
- Each pixel is a separate `glBegin()` and `glEnd()` pair. This is slow for large scenes, but the window is only 1000 by 600 pixels.
- Filled shapes are slower than a built-in fill.

### Risks
- `tools/make_report.py` checks the first sample pixel of four runs against fixed coordinates. Changing the geometry of those runs stops the report script until its constants are updated, see [ADR-0006](0006-generate-report-from-sources.md).
