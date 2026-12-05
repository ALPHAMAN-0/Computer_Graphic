# 10. Quality requirements

This section turns the quality goals of section 1 into scenarios that can be checked. No performance or availability target is stated in the repository, so the scenarios use the assignment as their source. Each measure is a visual or static check.

## Quality tree

```mermaid
flowchart LR
    q["Quality"]
    q --> fc["Functional suitability"]
    q --> maint["Maintainability"]
    q --> port["Portability"]
    q --> repro["Reproducibility"]
    fc --> fc1["All required parts drawn"]
    fc --> fc2["Only the required algorithms used"]
    maint --> m1["One file per scene"]
    maint --> m2["Constants for geometry"]
    port --> p1["Builds on Windows, Linux and macOS"]
    repro --> r1["Screenshots and report rebuilt by script"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Functional suitability | When the Problem 1 program starts, the first frame shows the flag, the Minar, the footpath, clouds and flowers in one 1000 by 600 window. | Visual check of `Report/screenshots/problem1.png`. | FR-16 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Functional suitability | When the Problem 2 program starts, the first frame shows the sky, ground, sun, clouds, two houses, a tree, a river, a boat and birds in one window. | Visual check of `Report/screenshots/problem2.png`. | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Algorithm rules | A reader checks Problem 1 for built-in line or circle calls. | Read the source. The only `glBegin()` in Problem 1 uses `GL_POINTS`, so no built-in line or circle is drawn. Checked by reading the file. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Reproducibility | A developer changes the scene geometry and runs the build script. | Screenshots and console output are regenerated. If a logged line run starts at a different pixel, `tools/make_report.py` stops with a message. The constants must then be updated by hand. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Portability | A user on macOS runs the build script. | The script links the OpenGL and GLUT frameworks and adds `-DGL_SILENCE_DEPRECATION`. Target not defined for other platforms. Not run for this document. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Maintainability | A developer adds a new object to Problem 2. | The change touches one scene file, one drawing function and `display()`. Target not defined. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Status

QS-01 and QS-02 are supported by the screenshots in `Report/screenshots/`. QS-03 is supported by the source. QS-04 is partly met, because the report script needs manual constant updates, see [section 11](11-risks-and-technical-debt.md), R-03. QS-05 is not verified. QS-06 is supported by the structure of the source, not by a test.

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`, `Report/screenshots/problem1.png`, `Report/screenshots/problem2.png`
