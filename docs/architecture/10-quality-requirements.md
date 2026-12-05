# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
    q["Quality"]
    q --> fc["Functional correctness"]
    q --> maint["Maintainability"]
    q --> port["Portability"]
    q --> repro["Reproducibility"]
    fc --> fc1["All required parts drawn"]
    fc --> fc2["Only the required algorithms used"]
    maint --> m1["One file per scene"]
    maint --> m2["Constants for geometry"]
    port --> p1["Builds on Windows Linux and macOS"]
    repro --> r1["Screenshots and report rebuilt by script"]
```

## Quality scenarios

No performance or availability targets are stated in the repository. The scenarios below use the assignment as their source. The measure is a visual or static check.

| ID | Quality | Scenario | Measure |
|----|---------|----------|---------|
| QS-01 | Functional correctness | When the Problem 1 program starts, the first frame shows the flag, the Minar, the footpath, clouds and flowers in one 1000 by 600 window. | Visual check of `Report/screenshots/problem1.png`. |
| QS-02 | Functional correctness | When the Problem 2 program starts, the first frame shows the sky, ground, sun, clouds, two houses, a tree, a river, a boat and birds in one window. | Visual check of `Report/screenshots/problem2.png`. |
| QS-03 | Algorithm rules | A reader checks Problem 1 for built-in line or circle calls. | Read the source. The only `glBegin()` in Problem 1 uses `GL_POINTS`, so no built-in line or circle is drawn. This was checked by reading the file. |
| QS-04 | Reproducibility | A developer changes the scene geometry and runs the build script. | Screenshots and console output are regenerated. If a logged line run starts at a different pixel, `tools/make_report.py` stops with a message. |
| QS-05 | Portability | A user on macOS runs the build script. | The script links OpenGL and GLUT frameworks and adds `-DGL_SILENCE_DEPRECATION`. Not checked on any platform for this document. |
| QS-06 | Maintainability | A developer adds a new object to Problem 2. | The change touches one scene file, one drawing function and `display()`. |

## Status
QS-01 and QS-02 are supported by the screenshots in `Report/screenshots/`. QS-03 is supported by the source. QS-04 is partly met, because the report script needs manual constant updates, see [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md). QS-05 is not verified.
