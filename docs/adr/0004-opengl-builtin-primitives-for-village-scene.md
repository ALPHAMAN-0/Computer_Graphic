# ADR-0004: Use OpenGL built-in primitives for the village scene

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no file in the repository is dated.

## Context
The Problem 2 brief allows OpenGL's own drawing calls. It names `GL_LINES`, `GL_TRIANGLES`, `GL_QUADS`, `GL_POLYGON` and, optionally, `GL_POINTS`. It says there is no need to write DDA, Bresenham or Midpoint code. The scene reuses one house at two sizes, so the code needs a way to place and scale objects.

## Decision
We draw the scene with `glBegin()` and `glEnd()` blocks using `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` and `GL_LINES`. Each object is drawn around its own origin inside `glPushMatrix()` and `glPopMatrix()`, then moved and scaled with `glTranslatef()` and `glScalef()`. See `Problem2_Village_Scenery/village_scenery.cpp`.

## Alternatives Considered
### Alternative 1: Write custom line and circle algorithms, as in Problem 1
- **Pros**: Consistent with Problem 1.
- **Cons**: Not needed for this problem. More code to write and check.
- **Why not**: The brief says there is no need to implement them.

### Alternative 2: Store the scene in a data file and load it
- **Pros**: The layout could change without recompiling.
- **Cons**: More code. The scene is fixed for a course assignment.
- **Why not**: (inferred) The repository has no data files and no loader.

### Alternative 3: Copy each house as separate code
- **Pros**: No transform calls needed.
- **Cons**: Duplicates the house drawing code for each copy.
- **Why not**: The code has one `drawHouse()` function that is called twice with different positions and scales.

## Consequences
### Positive
- Short code. One helper for each primitive type.
- Reuse through transforms, so `drawHouse()` and `drawCloud()` are written once.

### Negative
- The layout is hard-coded in `display()`. Moving an object means editing numbers in the source.
- No interaction, animation or input handling.

### Risks
- Fixed-function calls depend on the legacy OpenGL pipeline, see [ADR-0002](0002-cpp-opengl-glut-for-graphics.md).
