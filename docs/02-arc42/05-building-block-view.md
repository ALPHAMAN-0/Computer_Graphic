# 5. Building block view

This section explains the parts of the suite, from the whole down to the scenes and the tools. The diagrams are in the C4 model, and this page lists each block with its responsibility and source path.

## Level 1: main blocks

Whitebox of the whole suite. For the diagram, see [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Problem 1 Scene | Draws the Bangladesh Tribute Scene with DDA, Bresenham and Midpoint Circle. Prints sample points on the first frame. | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` |
| Problem 2 Scene | Draws the Simple Village Scenery with OpenGL built-in primitives. | `Problem2_Village_Scenery/village_scenery.cpp` |
| Capture Harness | Includes a scene file, reads the first frame back, writes a PPM image and exits. | `tools/capture_frame.cpp` |
| Build Script | Compiles both scenes and the harness, runs the harness, converts the image to PNG and saves the console output. | `tools/build_and_capture.sh` |
| Report Generator | Builds the DOCX report from the sources, screenshots and console output, then asks LibreOffice for the PDF. | `tools/make_report.py` |
| Report folder | Holds the screenshots, console output, DOCX and PDF. | `Report/` |
| Build folder | Holds the compiled programs and the PPM images. | `build/` |

## Level 2: Problem 1 Scene

The scene is one file with three layers: the plotting and algorithm layer, the scene parts, and the window and console code. For the component diagram, see [C4 Level 3: Problem 1 Scene](../03-c4-model/03-component.md#problem-1-scene).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| `putPixel()` | Plots one pixel with `GL_POINTS`. The only drawing call used. | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` |
| `ddaLine()` | DDA line. Used for the flagpole, the grille bars, the platform line and the flower stems and leaves. | same file |
| `bresenhamLine()` | Bresenham line for all gentle and steep lines. Used for edges, borders and filled areas as scan-lines. | same file |
| `midpointCircle()` | Midpoint circle with options for filled and upper-half circles. Wrapped by `drawCircle()`, `fillCircle()`, `drawArc()` and `fillHalfCircle()`. | same file |
| `drawRect()` and `fillRect()` | Rectangle outline and filled rectangle, both built from Bresenham lines. | same file |
| `drawGround()` | Grass field below the horizon at y = 230. | same file |
| `drawFlag()` | Part A: flag frame, red sun, flagpole and the golden knob. | same file |
| `drawShaheedMinar()` and `drawPillar()` | Part B: sun behind the Minar, platform, five pillars and the arch. | same file |
| `drawFootpath()` | Part C: footpath with tile lines and edges. | same file |
| `drawCloud()` and `drawFlower()` | Part C: clouds and flowers. | same file |
| `display()` | Draws everything in back-to-front order, then calls `glFlush()`. | same file |
| `startLog()` and `shouldLog()` | Print the first five plotted points of selected runs, on the first frame only. | same file |
| `init()` and `main()` | Set the clear colour, the projection, the point size, and start GLUT. | same file |

## Level 2: Problem 2 Scene

The scene is one file. Each object is drawn around its own origin, then moved and scaled where it repeats. For the component diagram, see [C4 Level 3: Problem 2 Scene](../03-c4-model/03-component.md#problem-2-scene).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| `quad()`, `triangle()`, `circle()`, `line()` | Thin wrappers around `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` (60 sides) and `GL_LINES`. | `Problem2_Village_Scenery/village_scenery.cpp` |
| `drawSky()` and `drawGround()` | Sky with a colour gradient, and the green field below the horizon at y = 330. | same file |
| `drawSun()` and `drawCloud()` | Yellow sun, and white clouds made of four circles, scaled by 1.0, 0.8 and 1.1. | same file |
| `drawHouse()` | Body, roof, door and two windows with bars. Drawn twice, at two scales. | same file |
| `drawTree()` | Trunk and a four-circle leaf cluster. | same file |
| `drawRiver()` | One long quad across the width, with short wave lines. | same file |
| `drawMountain()` | Triangle mountain with a snow cap. Drawn four times. | same file |
| `drawBoat()` and `drawBird()` | Hull, mast and sail. Bird as a V shape of two lines. | same file |
| `display()` | Draws the scene back to front, then calls `glFlush()`. | same file |
| `init()` and `main()` | White clear colour, projection, line width 2, and GLUT start. | same file |

## Level 2: tools

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Harness macros | `SCENE_FILE` includes a scene. `main` is renamed. `glFlush()` is redefined to save the frame and exit. | `tools/capture_frame.cpp` |
| Build steps | `build_and_shoot()` runs for each problem: compile, compile the harness, run it, convert to PNG. | `tools/build_and_capture.sh` |
| Report steps | Reads the sources and the console output, builds the cover, sections and sample tables, and converts to PDF. Holds the `LINE_RUNS` and `CIRCLE_RUNS` constants. See [C4 Level 3: Report Generator](../03-c4-model/03-component.md#report-generator). | `tools/make_report.py` |

## Important interfaces between blocks

- **Scene to harness:** the harness includes the scene file at compile time through the `SCENE_FILE` macro. The scene does not know it is being captured.
- **Console to report:** the report reads `Report/problem1_console_output.txt` and matches each line against a fixed pattern. The four logged line runs also have a fixed start pixel, see [ADR-0006](../04-adr/0006-generate-report-from-sources.md).
- **Build to report:** the build script writes the PNG files and console text that the report reads.

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/capture_frame.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
