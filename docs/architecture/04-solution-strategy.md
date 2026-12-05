# 4. Solution strategy

The strategy follows from the assignment. Problem 1 teaches the algorithms, so the code draws everything by hand. Problem 2 teaches OpenGL, so the code uses the built-in primitives. The tools keep the report in step with the code.

| Choice | Why | Details |
|--------|-----|---------|
| C++ with OpenGL and GLUT | Named by the assignment. Runs on the three desktop platforms. | [ADR-0002](../adr/0002-cpp-opengl-glut-for-graphics.md) |
| Hand-written DDA, Bresenham and Midpoint Circle, with one point-plot function | The assignment forbids built-in line and circle functions for Problem 1. | [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) |
| OpenGL built-in primitives for the village | The assignment allows them for Problem 2. | [ADR-0004](../adr/0004-opengl-builtin-primitives-for-village-scene.md) |
| Object transforms (`glPushMatrix()`, `glTranslatef()`, `glScalef()`) | Lets one house function serve two houses and one cloud function serve three clouds. | [05-building-block-view.md](05-building-block-view.md) |
| Harness that compiles the scene unchanged and saves the first frame | Repeatable screenshots, and no capture code in the assignment files. | [ADR-0005](../adr/0005-screenshot-capture-harness.md) |
| Report generated from the sources and the console output | Listings and sample tables match the code. | [ADR-0006](../adr/0006-generate-report-from-sources.md) |
| Constants for scene geometry, placed inside `display()` or the scene functions | Simple to read. No configuration files. | [05-building-block-view.md](05-building-block-view.md) |
| Flat colours and no textures | Required by the assignment. Keeps the code short. | [02-architecture-constraints.md](02-architecture-constraints.md) |

Quality goals are in [01-introduction-and-goals.md](01-introduction-and-goals.md). How the strategy meets them is in [10-quality-requirements.md](10-quality-requirements.md).
