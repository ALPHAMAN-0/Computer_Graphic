# 5. Building block view

## Level 1: main blocks

```mermaid
flowchart TB
    p1["Problem 1 scene Bangladesh Tribute"]
    p2["Problem 2 scene Village Scenery"]
    harness["Screenshot harness capture_frame"]
    build["Build script build_and_capture"]
    report["Report generator make_report"]
    outdir["Report folder console output PNG DOCX PDF"]
    bin["build folder binaries and PPM files"]
    build -->|builds| p1
    build -->|builds| p2
    build -->|builds with| harness
    harness -->|includes unchanged| p1
    harness -->|includes unchanged| p2
    harness -->|writes| bin
    build -->|writes console output| outdir
    report -->|reads source and output| p1
    report -->|reads source and output| p2
    report -->|reads console output and PNG| outdir
    report -->|writes DOCX and PDF| outdir
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Problem 1 scene | Draws the Bangladesh Tribute Scene with DDA, Bresenham and Midpoint Circle. Prints sample points on the first frame. | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` |
| Problem 2 scene | Draws the Village Scenery with OpenGL built-in primitives. | `Problem2_Village_Scenery/village_scenery.cpp` |
| Screenshot harness | Includes a scene file, reads the first frame back, writes a PPM image and exits. | `tools/capture_frame.cpp` |
| Build script | Compiles both scenes and the harness, runs the harness, converts the image to PNG and saves the console output. | `tools/build_and_capture.sh` |
| Report generator | Builds the DOCX report from the sources, screenshots and console output, then converts it to PDF. | `tools/make_report.py` |
| Report folder | Holds the generated report, screenshots and console output. | `Report/` |
| Build folder | Holds the compiled programs and the PPM images. | `build/` |

## Level 2: Problem 1 scene

The scene is one file. It has three layers: the plotting and algorithm layer, the scene parts, and the window and console code.

```mermaid
flowchart TB
    disp["display and init and main"]
    scene["Scene parts drawGround drawFlag drawShaheedMinar drawFootpath drawCloud drawFlower"]
    helpers["Rectangle helpers drawRect fillRect"]
    algo["Algorithms ddaLine bresenhamLine midpointCircle"]
    pix["putPixel draws one GL_POINTS vertex"]
    log["Console log startLog and shouldLog"]
    disp --> scene
    disp --> log
    scene --> helpers
    scene --> algo
    helpers --> algo
    algo --> pix
    algo --> log
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| `putPixel()` | Plots one pixel with `GL_POINTS`. The only drawing call used. | `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` |
| `ddaLine()` | DDA line. Used for the flagpole, the grille bars, the platform line and the flower stems and leaves. | same file |
| `bresenhamLine()` | Bresenham line for all gentle and steep lines. Used for edges, borders and filled areas as scan-lines. | same file |
| `midpointCircle()` | Midpoint circle with options for filled and upper half. Wrapped by `drawCircle()`, `fillCircle()`, `drawArc()` and `fillHalfCircle()`. | same file |
| `drawRect()` and `fillRect()` | Rectangle outline and filled rectangle, both built from Bresenham lines. | same file |
| `drawGround()` | Grass field below the horizon at y = 230. | same file |
| `drawFlag()` | Part A: flag frame, red sun, flagpole and the golden knob. | same file |
| `drawShaheedMinar()` and `drawPillar()` | Part B: sun behind the Minar, platform, five pillars and the arch. | same file |
| `drawFootpath()` | Part C: footpath with tile lines and edges. | same file |
| `drawCloud()` and `drawFlower()` | Part C: clouds and flowers. | same file |
| `display()` | Draws everything in back-to-front order. Calls `glFlush()` at the end. | same file |
| `startLog()` and `shouldLog()` | Print the first five plotted points of selected runs, on the first frame only. | same file |
| `init()` and `main()` | Set the clear colour, the projection, the point size and start GLUT. | same file |

## Level 2: Problem 2 scene

The scene is one file. Each object is drawn around its own origin, then moved and scaled.

```mermaid
flowchart TB
    disp2["display and init and main"]
    objs["Objects drawSky drawGround drawSun drawCloud drawHouse drawTree drawRiver drawMountain drawBoat drawBird"]
    prim["Primitive helpers quad triangle circle line"]
    gl["OpenGL built-in calls glBegin glEnd"]
    disp2 --> objs
    objs --> prim
    prim --> gl
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| `quad()`, `triangle()`, `circle()`, `line()` | Thin wrappers around `GL_QUADS`, `GL_TRIANGLES`, `GL_POLYGON` (60 sides) and `GL_LINES`. | `Problem2_Village_Scenery/village_scenery.cpp` |
| `drawSky()` and `drawGround()` | Sky with a colour gradient, and the green field below the horizon at y = 330. | same file |
| `drawSun()` and `drawCloud()` | Yellow sun and white clouds made of four circles, scaled by 1.0, 0.8 and 1.1. | same file |
| `drawHouse()` | Body, roof, door and two windows with bars. Used twice. | same file |
| `drawTree()` | Trunk and four-circle leaf cluster. | same file |
| `drawRiver()` | One long quad across the width, with short wave lines. | same file |
| `drawMountain()` | Triangle mountain with a snow cap. Used four times. | same file |
| `drawBoat()` and `drawBird()` | Hull, mast and sail. Bird as a V shape of two lines. | same file |
| `display()` | Draws the scene back to front. Calls `glFlush()`. | same file |
| `init()` and `main()` | White clear colour, projection, line width 2, and GLUT start. | same file |

## Level 2: tools

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Harness macros | `SCENE_FILE` includes a scene. `main` is renamed. `glFlush()` is redefined to save the frame and exit. | `tools/capture_frame.cpp` |
| Build steps | `build_and_shoot()` runs for each problem: compile, compile harness, run, PNG. | `tools/build_and_capture.sh` |
| Report steps | Reads sources and output. Builds the cover, sections and sample tables. Converts to PDF. Holds the `LINE_RUNS` and `CIRCLE_RUNS` constants. | `tools/make_report.py` |
