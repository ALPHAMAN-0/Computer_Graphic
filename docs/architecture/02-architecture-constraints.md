# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Programs are C++ and use OpenGL with GLUT (freeglut on Windows and Linux). | Source file comments and includes in `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` and `Problem2_Village_Scenery/village_scenery.cpp`. |
| Fixed-function OpenGL calls only (`glBegin()`, `glVertex2f()`, `glColor3f()`, `glPushMatrix()`). No shaders. | Source files. |
| Window size is 1000 by 600 pixels. The projection is `gluOrtho2D(0, 1000, 0, 600)`, so one unit is one pixel. | Constants `WIDTH` and `HEIGHT` in both scenes. |
| Problem 1 may draw lines and circles only with DDA, Bresenham and Midpoint Circle. The only OpenGL drawing call is one point plot. | Assignment document, Problem 1. |
| Problem 2 must use OpenGL built-in primitives, with at least four different types. | Assignment document, Problem 2. |
| No textures. Flat colours, except the sky gradient in Problem 2. | Assignment document and `drawSky()` in the Problem 2 source. |
| Screenshot harness and report tools use Python 3 (python-docx, Pillow) and LibreOffice (`soffice`). | Imports in `tools/make_report.py`, the call in `tools/build_and_capture.sh`. |
| The build script needs bash, `c++` and the Python 3 Pillow package. | `tools/build_and_capture.sh`. |

## Organisational constraints
- The work is a course assignment. The assignment document sets the scope, the parts and the report contents.
- The repository does not state a deadline.
- The report must contain the source code, a screenshot and sample point outputs for each problem.

## Conventions
- One source file per problem. Each file has a comment block at the top that names the algorithm used for each part.
- Algorithm functions are named after the algorithm (`ddaLine`, `bresenhamLine`, `midpointCircle`). Scene parts are named `draw...` or `fill...`.
- The report scripts use constants for the file paths, and the output folder is `Report/`.
- Generated files go in `build/` (binaries and PPM images) and `Report/` (console output, screenshots, DOCX and PDF).
