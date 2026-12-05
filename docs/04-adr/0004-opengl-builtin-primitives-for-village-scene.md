---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Use OpenGL built-in primitives for the village scene

## Context and Problem Statement

The Problem 2 brief allows OpenGL's own drawing calls. It names `GL_LINES`, `GL_TRIANGLES`, `GL_QUADS` and `GL_POLYGON`, and optionally `GL_POINTS`. It says there is no need to write DDA, Bresenham or Midpoint Circle code. The scene reuses one house at two sizes and one cloud at three sizes, so the code also needs a way to place and scale objects. How should the village scene draw its shapes?

## Decision Drivers

* The brief allows the built-in primitives for Problem 2
* Shapes that repeat should be written once
* The code should stay short for a small scene

## Considered Options

* OpenGL built-in primitives with transforms for placement and scale
* Custom line and circle algorithms, as in Problem 1
* A scene file loaded at run time
* Separate drawing code for each copy of an object

## Decision Outcome

Chosen option: "OpenGL built-in primitives with transforms for placement and scale", because the brief allows these calls and the transforms let one function draw several copies of an object.

We draw the scene with `glBegin()` and `glEnd()` blocks using `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` and `GL_LINES`. Objects that repeat or move (clouds, houses, the tree, the boat and the birds) are drawn around their own origin inside `glPushMatrix()` and `glPopMatrix()`, then moved and scaled with `glTranslatef()` and `glScalef()`. See `Problem2_Village_Scenery/village_scenery.cpp`.

### Consequences

* Good, because the code is short, with one helper for each primitive type.
* Good, because `drawHouse()` and `drawCloud()` are written once and called several times.
* Bad, because the layout is hard-coded in `display()`. Moving an object means editing numbers in the source.
* Bad, because the scene has no interaction and no animation.

### Confirmation

The Problem 2 source uses only the OpenGL built-in calls, with no DDA, Bresenham or Midpoint code. A reader can check this by reading the file. No automated test checks it (see [RTM](../05-rtm/README.md), NFR-03).

## Pros and Cons of the Options

### Custom line and circle algorithms, as in Problem 1

* Good, because it is consistent with Problem 1.
* Bad, because it is not needed for this problem, and it adds code to write and check.
* Bad, because the brief says there is no need to implement them.

### A scene file loaded at run time

* Good, because the layout could change without recompiling.
* Bad, because it needs more code, and the scene is fixed for the assignment (inferred).
* Bad, because the repository has no data files and no loader.

### Separate drawing code for each copy of an object

* Good, because no transform calls are needed.
* Bad, because the drawing code is repeated for each copy.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Problem2_Village_Scenery/village_scenery.cpp`, `Report/screenshots/problem2.png`. The date is the first commit that contains the evidence (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.

The fixed-function calls depend on the legacy OpenGL pipeline, see [ADR-0002](0002-cpp-opengl-glut-for-graphics.md).
