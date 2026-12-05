# 2. Architecture constraints

This section lists the limits that the design must respect. They come from the assignment, the source code and the tools.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The programs are C++ and use OpenGL with GLUT (freeglut on Windows and Linux). | Includes and compile lines in the header comments of `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` and `Problem2_Village_Scenery/village_scenery.cpp`. |
| Fixed-function OpenGL calls only (`glBegin()`, `glVertex2f()`, `glColor3f()`, `glPushMatrix()`). No shaders. | Both source files. A search finds no shader call. |
| The window is 1000 by 600 pixels. The projection is `gluOrtho2D(0, 1000, 0, 600)`, so one unit is one pixel. | Constants `WIDTH` and `HEIGHT` in both scenes. |
| Problem 1 may draw lines and circles only with DDA, Bresenham and Midpoint Circle. The only OpenGL drawing call is one point plot (`GL_POINTS`). | Assignment document, Problem 1. Source: `putPixel()`. |
| Problem 2 must use OpenGL built-in primitives, at least four different types. | Assignment document, Problem 2. |
| No textures. Flat colours, except the sky gradient in Problem 2. | Assignment document. `drawSky()` in the Problem 2 source. |
| The screenshot and report tools use Python 3 with python-docx, LibreOffice (`soffice`) and Pillow. | Imports in `tools/make_report.py` (python-docx). The PNG conversion in `tools/build_and_capture.sh` (Pillow). |
| The build script needs bash, `c++`, OpenGL and GLUT, and Python 3 with Pillow. It runs on macOS and Linux only. | `tools/build_and_capture.sh`, which tests `uname` and sets the libraries for Darwin or other systems. |

## Organisational constraints

- The work is a course assignment. The assignment document sets the scope, the parts and the report contents.
- The repository does not state a deadline.
- The report must contain the source code, a screenshot and sample point outputs for each problem.

## Conventions

- One source file per problem. Each file has a comment block at the top that names the algorithm used for each part.
- Algorithm functions are named after the algorithm (`ddaLine`, `bresenhamLine`, `midpointCircle`). Scene parts are named `draw...` or `fill...`.
- The report script keeps the file paths as constants, and writes to the `Report/` folder.
- Generated files go in `build/` (binaries and PPM images) and `Report/` (console output, screenshots, DOCX and PDF). Both folders are tracked in git today, see [section 11](11-risks-and-technical-debt.md), R-02.

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
