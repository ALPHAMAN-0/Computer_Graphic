---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Capture screenshots with a harness that includes the scene file

## Context and Problem Statement

The report needs a screenshot of the first frame of each program. The scene source files are assignment code, so they should not hold screenshot logic. A manual screenshot cannot be repeated exactly after a code change. How should the first frame of each scene be captured?

## Decision Drivers

* The scene files should stay free of capture code
* The screenshot must be repeatable after a change
* The window size and the frame must not depend on the person who takes the picture

## Considered Options

* A harness that includes the unchanged scene file through a macro
* Screenshots taken by hand
* Capture code added to each scene file

## Decision Outcome

Chosen option: "A harness that includes the unchanged scene file through a macro", because it keeps the assignment code free of tooling and gives a repeatable frame with one command.

`tools/capture_frame.cpp` includes a scene file through the `SCENE_FILE` macro. It renames the scene's `main` and redefines `glFlush()`. After the first frame, the redefined call reads the pixels with `glReadPixels()`, writes a binary PPM file to the path in the `SHOT` environment variable, and exits. `tools/build_and_capture.sh` builds both programs, runs the harness, saves the console output to `Report/`, and converts the PPM file to PNG.

### Consequences

* Good, because screenshots and console output can be regenerated with one command.
* Good, because the scene files are compiled unchanged.
* Bad, because the macro trick is fragile. It relies on the names `main` and `glFlush`, and on the scene calling `glFlush()` once.
* Bad, because only the first frame can be captured.

### Confirmation

The scene files contain no capture code, and the build script compiles each scene with the harness. A reader can check this by reading `tools/capture_frame.cpp` and `tools/build_and_capture.sh`.

## Pros and Cons of the Options

### Screenshots taken by hand

* Good, because no tooling is needed.
* Bad, because the result is not repeatable, and it is easy to get the window size or the frame wrong (inferred).

### Capture code added to each scene file

* Good, because no macro is needed.
* Bad, because it mixes tooling into the assignment code and changes the submitted source (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `tools/capture_frame.cpp`, `tools/build_and_capture.sh`. The date is the first commit that contains the evidence (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed. The harness header says it is not part of the assignment code.

Risk: a compiler or GLUT header change could break the macro redefinition with no clear error. The build script has no check for this. The harness also does not check the result of `fopen()`, so a bad `SHOT` path fails without a clear message, see [arc42 section 8](../02-arc42/08-crosscutting-concepts.md).
