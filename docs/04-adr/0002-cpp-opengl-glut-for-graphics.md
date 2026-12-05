---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Use C++ with OpenGL and GLUT

## Context and Problem Statement

The course assignment asks for 2D pixel drawings in one window. It also asks for programs that call OpenGL drawing functions such as `glBegin()`, `glVertex2f()` and `glColor3f()`. Which language, graphics API and window toolkit should the two programs use?

## Decision Drivers

* The assignment names OpenGL functions and asks for one window
* The programs must build on Windows, Linux and macOS
* Each program should need few dependencies

## Considered Options

* C++ with OpenGL and GLUT
* Python with a graphics library
* Modern OpenGL with shaders
* Write pixels to an image file only

## Decision Outcome

Chosen option: "C++ with OpenGL and GLUT", because the assignment names the OpenGL calls, GLUT gives one window with a redraw callback, and the source comments give the build lines for the three platforms.

We write each program as one C++ source file. The files use the fixed-function OpenGL calls, and GLUT for the window and the display callback. See `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` and `Problem2_Village_Scenery/village_scenery.cpp`.

### Consequences

* Good, because each program is one file with few dependencies.
* Good, because the same source is meant to compile on Windows, Linux and macOS with the flags in the source comments. No build on these platforms is run in the repository (see [ADR-0007](0007-shell-script-build-without-build-system.md)).
* Bad, because the fixed-function pipeline is old. The macOS build script adds `-DGL_SILENCE_DEPRECATION` to hide the deprecation warnings.
* Bad, because there are no shaders, so the scenes have no effects beyond flat colours and simple shading.

### Confirmation

Both scene files include only the GLUT header (`GL/glut.h` or `GLUT/glut.h`) and use no shader call. `tools/build_and_capture.sh` compiles them with `c++`.

## Pros and Cons of the Options

### Python with a graphics library

* Good, because the code is shorter and easy to run.
* Bad, because the assignment names OpenGL functions, so a Python drawing library would not meet the brief (inferred).

### Modern OpenGL with shaders

* Good, because it is the current API and has no deprecation warnings on macOS.
* Bad, because it needs much more setup code for a 2D scene (inferred).
* Bad, because the assignment asks for the immediate-mode calls, and the scenes need no shaders (inferred).

### Write pixels to an image file only

* Good, because no window library is needed.
* Bad, because the programs cannot run as a window, and the assignment asks for a window.
* Neutral, because an image output exists only for the screenshot tool, see [ADR-0005](0005-screenshot-capture-harness.md).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`. The date is the first commit that contains the evidence (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.

The three platform builds are described in source comments only. This is risk R-05 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
