# Requirements traceability matrix

**Last reviewed:** 2026-12-05

## 1. Sources and legend

**Where the requirements come from.** The requirements come from the assignment document in the repository, `Assignment Problems and Instructions. (1).pdf`. The README is one line and has no requirements. The code has no issue tracker or other requirement files. The "Source" column says which source applies to each row.

**Status legend**

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading can tell. |
| `Partial` | Some of the requirement is met. The gap is described in the row or in section 4. |
| `Not implemented` | Described in the docs but missing in the code. |
| `Unverified` | Cannot be confirmed from static reading. Needs a build, a run or a manual check. |

**Verification.** No automated test exists in the repository. Visual evidence is listed where a screenshot exists. The visual check was not repeated for this document.

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Problem 1: draw the flag frame (rectangle border) with Bresenham lines. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawFlag()`, `drawRect()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-02 | Problem 1: draw the red sun with Midpoint Circle, placed slightly left of centre. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawFlag()`, `fillCircle()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-03 | Problem 1: add a flagpole drawn with DDA lines. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawFlag()`, `ddaLine()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-04 | Problem 1: Shaheed Minar base platform as one wide rectangle. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawShaheedMinar()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-05 | Problem 1: five vertical pillars, with the middle pillar the tallest and the others shorter on both sides. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawShaheedMinar()`, `drawPillar()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-06 | Problem 1: top arch made from Midpoint Circle arc points. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`fillHalfCircle()`, `drawArc()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-07 | Problem 1, Part C: two extra elements from the list. The code has three: footpath (Bresenham), clouds (Midpoint Circle) and flowers (Midpoint Circle and DDA). | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`drawFootpath()`, `drawCloud()`, `drawFlower()`) | None (no automated test). Visual: `Report/screenshots/problem1.png` | Implemented |
| FR-08 | Problem 1: print the first five plotted points of several algorithm runs to the console during the first frame. | `Assignment Problems and Instructions. (1).pdf` | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-generate-report-from-sources.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`startLog()`, `shouldLog()`); output in `Report/problem1_console_output.txt` | None (no automated test) | Implemented |
| FR-09 | Problem 2: sky and ground as large rectangles, sun as a circle or polygon, and two or three clouds. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-opengl-builtin-primitives-for-village-scene.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`drawSky()`, `drawGround()`, `drawSun()`, `drawCloud()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-10 | Problem 2: two houses, each with a rectangle body, a triangle roof, a door and at least one window. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-opengl-builtin-primitives-for-village-scene.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`drawHouse()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-11 | Problem 2: one tree with a rectangle trunk and a polygon leaf cluster. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`drawTree()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-12 | Problem 2: a river or road as one long quad or polygon across the scene. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`drawRiver()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-13 | Problem 2, Part C: two extra elements from the list. The code has three: boat, birds (V shape) and mountains. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`drawBoat()`, `drawBird()`, `drawMountain()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-14 | Problem 2: at least four different OpenGL primitives, different colours for the major objects, one complete scene on one screen. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-opengl-builtin-primitives-for-village-scene.md) | `Problem2_Village_Scenery/village_scenery.cpp` (`quad()`, `triangle()`, `circle()`, `line()`) | None (no automated test). Visual: `Report/screenshots/problem2.png` | Implemented |
| FR-15 | Report with source code, a screenshot of each output, and a short report with the algorithm or primitive used for each part and sample outputs. | `Assignment Problems and Instructions. (1).pdf` | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-generate-report-from-sources.md) | `tools/make_report.py`, `Report/Lab_Assignment_Report.pdf` | None (no automated test). The PDF and DOCX are binary and were not read for this matrix. | Unverified |
| NFR-01 | Problem 1: only DDA, Bresenham and Midpoint Circle for lines and circles. No built-in line or circle functions. The only OpenGL drawing call is a single-point plot. | `Assignment Problems and Instructions. (1).pdf` | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-hand-written-line-and-circle-algorithms.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (`putPixel()`, `ddaLine()`, `bresenhamLine()`, `midpointCircle()`) | None (no automated test) | Implemented |
| NFR-02 | Problem 1: each straight edge is labelled as DDA or Bresenham, and each arc is labelled as Midpoint Circle. | `Assignment Problems and Instructions. (1).pdf` | [§5](../architecture/05-building-block-view.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (comment block at the top, and comments at each draw call) | None (no automated test) | Implemented |
| NFR-03 | Problem 2: only OpenGL built-in drawing calls. No DDA, Bresenham or Midpoint code. | `Assignment Problems and Instructions. (1).pdf` | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-opengl-builtin-primitives-for-village-scene.md) | `Problem2_Village_Scenery/village_scenery.cpp` | None (no automated test) | Implemented |
| NFR-04 | Both programs build on Windows, Linux and macOS with the compile lines in the source comments. | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (source comments, see the Compile lines) | [§7](../architecture/07-deployment-view.md), [ADR-0002](../adr/0002-cpp-opengl-glut-for-graphics.md) | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh` | None (no automated test). Not built for this document. | Unverified |
| NFR-05 | Screenshots, console output and report are regenerated from the code by script. | Inferred from code (`tools/` scripts) | [§7](../architecture/07-deployment-view.md), [ADR-0005](../adr/0005-screenshot-capture-harness.md), [ADR-0006](../adr/0006-generate-report-from-sources.md) | `tools/build_and_capture.sh`, `tools/capture_frame.cpp`, `tools/make_report.py` | None (no automated test) | Partial |

## 3. Coverage summary

- **Requirements:** 20 in total, 15 functional (FR) and 5 non-functional (NFR).
- **Automated tests:** 0 of 20 have an automated test.
- **Implemented:** 17 (14 FR and 3 NFR), on the basis of static reading.
- **Partial:** 1 (NFR-05). The report script hard-codes coordinates, see section 4.
- **Unverified:** 2 (FR-15 and NFR-04). The report binary files were not read, and no platform build was run.
- **Not implemented:** 0. Every requirement the assignment names is in the code.

## 4. Gaps

**Requirements without tests.** All 20 rows. The repository has no automated test.

**Partial or unverified rows.**
- NFR-05: `tools/make_report.py` has fixed coordinates in `LINE_RUNS` and `CIRCLE_RUNS`. The script stops if a run changes, so the update is manual.
- FR-15: the report PDF and DOCX could not be read here. Content has not been checked against the requirement.
- NFR-04: the platform builds are described in comments only, and were not run.

**Documented features missing from the code.** None found. The README has no feature list. The assignment lists more extra elements than the code uses (sun rays, stars, fence, cow and a flag on a pole). The brief asks for two in each problem, and the code has at least two, so these are not gaps.

**Requirement-to-design gap.** Requirements FR-08 and NFR-05 depend on the console log and the report script, which are not covered by any test or check beyond the first-pixel check in the report script.
