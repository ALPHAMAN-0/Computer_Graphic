# ADR-0002: Use C++ with OpenGL and GLUT

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no file in the repository is dated.

## Context
The course assignment asks for 2D pixel drawings in one window. It also asks for programs that call OpenGL drawing functions such as `glBegin()`, `glVertex2f()` and `glColor3f()`. The source comments give compile lines for Windows (Code::Blocks or MinGW with freeglut), Linux (`g++` with `-lGL -lGLU -lglut`) and macOS (`clang++` with the OpenGL and GLUT frameworks). The programs need a window and a redraw callback, and nothing else.

## Decision
We write each program as one C++ source file. The files use the fixed-function OpenGL calls and GLUT for the window and the display callback. See `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` and `Problem2_Village_Scenery/village_scenery.cpp`.

## Alternatives Considered
### Alternative 1: Python with a graphics library
- **Pros**: Shorter code. Easy to run.
- **Cons**: The assignment names OpenGL functions, so the language choice is fixed by the course.
- **Why not**: (inferred) The brief requires OpenGL built-in calls, so a Python drawing library would not meet it.

### Alternative 2: Modern OpenGL with shaders
- **Pros**: Current API. Supported on macOS without deprecation warnings.
- **Cons**: Much more setup code for a 2D scene. Not what the assignment asks for.
- **Why not**: (inferred) The assignment names the immediate-mode calls, and the scenes need no shaders.

### Alternative 3: Write pixels to an image file only
- **Pros**: No window library needed.
- **Cons**: Cannot be run interactively as a window. The assignment asks for a window.
- **Why not**: (inferred) The assignment asks for a single window. The image output exists only for the screenshot tool, see [ADR-0005](0005-screenshot-capture-harness.md).

## Consequences
### Positive
- Each program is one file with few dependencies.
- The same source compiles on Windows, Linux and macOS with the flags in the source comments.

### Negative
- The fixed-function pipeline is old. On macOS the build script adds `-DGL_SILENCE_DEPRECATION` to hide the deprecation warnings, see `tools/build_and_capture.sh`.
- No shaders, so no effects beyond flat colours and simple shading.

### Risks
- The three platform builds are described in comments only. This repository has no build check for them, see [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
