# ADR-0005: Capture screenshots with a harness that includes the scene file

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no file in the repository is dated.

## Context
The report needs a screenshot of the first frame of each program. The scene source files are assignment code, so they should not contain screenshot logic. A manual screenshot cannot be repeated exactly after a code change.

## Decision
`tools/capture_frame.cpp` includes a scene file through the `SCENE_FILE` macro. It renames the scene's `main` and redefines `glFlush()`. After the first frame, the redefined call reads the pixels with `glReadPixels()`, writes a binary PPM file to the path in the `SHOT` environment variable, and exits. `tools/build_and_capture.sh` builds both programs, runs the harness, saves the console output to `Report/`, and converts the PPM file to PNG with Pillow.

## Alternatives Considered
### Alternative 1: Take screenshots by hand
- **Pros**: No tooling.
- **Cons**: Not repeatable. Easy to get the window size or the frame wrong.
- **Why not**: (inferred) The repository includes a script for this, so manual capture was not the chosen route.

### Alternative 2: Add capture code to each scene file
- **Pros**: No macro tricks.
- **Cons**: Mixes tooling into the assignment code. Changes the submitted source.
- **Why not**: (inferred) The harness comment says it "is not part of the assignment code".

## Consequences
### Positive
- Screenshots and console output can be regenerated with one command.
- The scene files are compiled unchanged.

### Negative
- The macro trick is fragile. It relies on the names `main` and `glFlush`, and on the scene calling `glFlush()` once.
- Only the first frame can be captured.

### Risks
- A compiler or GLUT header change could break the macro redefinition with no clear error. The build script has no check for this.
