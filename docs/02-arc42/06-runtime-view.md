# 6. Runtime view

This section shows the scenarios that matter most. The programs have no network, no input handling and no state between runs. Each scenario below is one run of one program, or one run of the tools.

## Scenario 1: Problem 1 opens its window

The first frame prints sample points while it draws. Later frames redraw the same picture, but nothing is printed, because `firstFrame` is false. Participant names match the [Level 3 components](../03-c4-model/03-component.md#problem-1-scene).

```mermaid
sequenceDiagram
    participant Viewer
    participant GLUT as OpenGL and GLUT
    participant Display as Window and Display
    participant Algo as Line and circle algorithms
    participant Log as Console Log
    Viewer->>GLUT: runs the Problem 1 program
    GLUT->>Display: first redraw
    Display->>Display: draws ground, clouds and footpath
    Display->>Algo: draws the Minar with pillars and arch
    Algo->>Log: reports points of logged runs
    Log-->>Viewer: prints the first five points of each logged run
    Display->>Algo: draws flowers and the flag
    Display->>GLUT: glFlush, the frame is shown
```

Order of drawing matters. The footpath is drawn before the Minar, so the platform covers its top end. The flag is drawn last. See `display()` in `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`.

## Scenario 2: Problem 2 opens its window

Each object is drawn in order, from back to front. No output is printed. Objects that repeat or move are placed with `glPushMatrix()`, `glTranslatef()` and `glScalef()`, then restored with `glPopMatrix()`. The sky, ground, sun, mountains and river use absolute coordinates.

```mermaid
sequenceDiagram
    participant Viewer
    participant GLUT as OpenGL and GLUT
    participant Display as Window and Display
    participant Obj as Scene Objects
    Viewer->>GLUT: runs the Problem 2 program
    GLUT->>Display: redraw
    Display->>Obj: sky, sun, mountains and clouds
    Display->>Obj: ground, river, houses and tree
    Display->>Obj: boat and birds
    Obj-->>GLUT: built-in primitives, with transforms where objects repeat
    Display->>GLUT: glFlush, the frame is shown
```

Source: `display()` in `Problem2_Village_Scenery/village_scenery.cpp`.

## Scenario 3: Rebuild screenshots and report

This is a development task, not a run of a scene. It has two steps: build and capture, then generate the report. Participant names match [C4 Level 2](../03-c4-model/02-container.md).

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Script as Build Script
    participant CC as C++ Compiler
    participant Harness as Capture Harness
    participant Files as Build and Report Files
    participant Report as Report Generator
    participant LO as LibreOffice
    Dev->>Script: runs from the repository root
    Script->>CC: compiles each scene and the harness
    Script->>Harness: runs the harness with SHOT set
    Harness->>Harness: first glFlush reads the pixels, writes the PPM and exits
    Script->>Files: converts PPM to PNG and saves the console text
    Dev->>Report: runs the report generator
    Report->>Files: reads the sources, console text and PNG images
    Report->>Files: writes the DOCX
    Report->>LO: converts the DOCX to PDF
    LO->>Files: writes the PDF
```

The harness includes the scene file at compile time, so the scene itself is unchanged. If a logged line run starts at a different pixel from the one the report expects, `tools/make_report.py` stops with a message. The check is in `line_run()`.

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`, `tools/capture_frame.cpp`, `tools/make_report.py`
