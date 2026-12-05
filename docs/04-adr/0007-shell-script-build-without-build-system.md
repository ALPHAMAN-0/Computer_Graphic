---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Build with a shell script and the plain C++ compiler, without a build system

## Context and Problem Statement

The repository has two single-file C++ programs and one screenshot harness. Each program has its own compile line in the source comments. The repository contains no Makefile, no CMake file and no IDE project file. How should the programs be built, and the screenshots taken, from the command line?

## Decision Drivers

* Two programs and one harness, with no third-party dependency to resolve
* One command should build, capture and save the console output
* The steps should be easy to read and to repeat on macOS and Linux

## Considered Options

* A shell script that calls the `c++` command directly
* A Makefile
* CMake
* IDE project files only (Code::Blocks)

## Decision Outcome

Chosen option: "A shell script that calls the `c++` command directly", because the repository has no dependencies to resolve, and one script can build, capture and save the output in one run (inferred).

`tools/build_and_capture.sh` compiles each scene and the harness with `c++`, adds the OpenGL and GLUT libraries for macOS or Linux, runs the harness, converts the image to PNG and saves the console output in `Report/`. We do not add a build system such as Make or CMake.

### Consequences

* Good, because one command builds, captures and saves the output.
* Good, because the only tools needed are the C++ compiler, OpenGL and GLUT, and Pillow for the PNG conversion.
* Bad, because the script supports macOS and Linux only. Windows builds use the IDE steps in the source comments.
* Bad, because no check builds the programs on each platform (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-05).

### Confirmation

`tools/build_and_capture.sh` is the only build entry point in the repository. A search of the tracked files finds no Makefile, CMake file or IDE project file.

## Pros and Cons of the Options

### A Makefile

* Good, because it is a common standard and tracks which files changed.
* Bad, because it is one more file type to maintain for two programs (inferred).

### CMake

* Good, because it works on several platforms with one description.
* Bad, because it is an extra tool and configuration for two single files (inferred).

### IDE project files only

* Good, because students can build in the IDE they already use.
* Bad, because the build cannot be repeated from the command line, and project files are tied to one IDE (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `tools/build_and_capture.sh`, the compile lines in the source comments of `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` and `Problem2_Village_Scenery/village_scenery.cpp`. The date is the first commit that contains the script (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.
