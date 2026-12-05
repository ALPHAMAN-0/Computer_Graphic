# 6. Runtime view

The programs have no network, no input handling and no state between runs. Each scenario below is one run of one program, or one run of the tools.

## Scenario 1: Problem 1 opens its window

The first frame prints sample points while it draws. Later frames redraw the same picture, but nothing is printed, because `firstFrame` is false.

```mermaid
sequenceDiagram
    participant User
    participant GLUT
    participant Display as display
    participant Algo as Line and circle algorithms
    User->>GLUT: run Problem 1 program
    GLUT->>Display: first redraw
    Display->>Display: draw ground, clouds, footpath
    Display->>Algo: draw Minar with pillars and arch
    Algo-->>Display: putPixel calls
    Display->>Algo: draw flowers and flag
    Algo-->>User: console prints first five points of each logged run
    Display->>GLUT: glFlush and frame is shown
```

Order of drawing matters. The footpath is drawn before the Minar, so the platform covers its top end. The flag is drawn last. See `display()` in `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`.

## Scenario 2: Problem 2 opens its window

Each object is drawn in order, from back to front. No output is printed.

```mermaid
sequenceDiagram
    participant User
    participant GLUT
    participant Display as display
    participant Obj as Scene objects
    User->>GLUT: run Problem 2 program
    GLUT->>Display: redraw
    Display->>Obj: sky, sun, mountains, clouds
    Display->>Obj: ground, river, houses, tree
    Display->>Obj: boat and birds
    Obj-->>GLUT: built-in primitives in a push and pop matrix
    Display->>GLUT: glFlush and frame is shown
```

Source: `display()` in `Problem2_Village_Scenery/village_scenery.cpp`.

## Scenario 3: Rebuild screenshots and report

This is a development task, not a run of a scene. It has three steps: build and capture, then generate the report.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Script as build_and_capture.sh
    participant Harness as capture_frame
    participant Scene as Scene file
    participant Py as make_report.py
    Dev->>Script: run from repository root
    Script->>Harness: compile harness with SCENE_FILE set
    Harness->>Scene: include scene, rename main
    Harness->>Harness: first glFlush reads pixels and writes PPM
    Script->>Script: convert PPM to PNG and save console output
    Dev->>Py: run make_report.py
    Py->>Py: check first sample pixels of logged runs
    Py->>Py: write DOCX then convert to PDF
```

If a logged line run starts at a different pixel from the one the report expects, `tools/make_report.py` stops with a message. The check is in `line_run()`.
