# C4 Level 3: Components, per significant container

This page zooms into the containers that have meaningful internal structure: the two scenes and the report generator. Each section has its own diagram. The two small containers are listed at the end.

## Problem 1 Scene

The Bangladesh Tribute Scene is one C++ file. Its lines and circles are built only from the three algorithms, and every pixel goes through one plotting function.

```mermaid
flowchart TB
    display["<b>Window and Display</b><br/>[Component: GLUT callbacks]<br/>Opens the window and draws the scene back to front"]
    subgraph p1Boundary ["Problem 1 Scene [Container: C++]"]
        parts["<b>Scene Parts</b><br/>[Component: C++ functions]<br/>Flag, Minar, footpath, clouds, flowers and ground"]
        shapes["<b>Shape Helpers</b><br/>[Component: C++ functions]<br/>Rectangle borders, filled rectangles, circles and arcs"]
        dda["<b>DDA Line</b><br/>[Component: ddaLine]<br/>Straight lines for the flagpole, grille bars and stems"]
        bres["<b>Bresenham Line</b><br/>[Component: bresenhamLine]<br/>Straight edges, borders and filled scan-lines"]
        mid["<b>Midpoint Circle</b><br/>[Component: midpointCircle]<br/>Suns, arch, clouds and flower petals"]
        pix["<b>Pixel Plotter</b><br/>[Component: putPixel]<br/>Plots one pixel as one GL_POINTS vertex"]
        log["<b>Console Log</b><br/>[Component: startLog and shouldLog]<br/>Prints the first five plotted points of selected runs"]
    end
    gl["<b>OpenGL and GLUT</b><br/>[External System]"]

    display -->|"Draws the scene using<br/>[function calls]"| parts
    parts -->|"Draws rectangles and circles through<br/>[function calls]"| shapes
    parts -->|"Draws straight edges with<br/>[function calls]"| dda
    parts -->|"Draws straight edges with<br/>[function calls]"| bres
    parts -->|"Draws circles and arcs with<br/>[function calls]"| mid
    shapes -->|"Fills rows and draws edges with<br/>[function calls]"| bres
    shapes -->|"Draws circles with<br/>[function calls]"| mid
    dda -->|"Plots every pixel through<br/>[function calls]"| pix
    bres -->|"Plots every pixel through<br/>[function calls]"| pix
    mid -->|"Plots every pixel through<br/>[function calls]"| pix
    dda -->|"Reports points of logged runs to<br/>[function calls]"| log
    bres -->|"Reports points of logged runs to<br/>[function calls]"| log
    mid -->|"Reports points of logged runs to<br/>[function calls]"| log
    pix -->|"Issues one GL_POINTS draw call to<br/>[OpenGL]"| gl

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class display,parts,shapes,dda,bres,mid,pix,log c4component
    class gl c4external
    style p1Boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Window and Display | Component | GLUT callbacks: `main()`, `init()`, `display()` | Opens the 1000 by 600 window and draws the scene back to front. |
| Scene Parts | Component | C++ functions | Draws Part A (flag), Part B (Shaheed Minar), Part C (footpath, clouds, flowers) and the grass field. |
| Shape Helpers | Component | `drawRect()`, `fillRect()`, `drawCircle()`, `fillCircle()`, `drawArc()`, `fillHalfCircle()` | Builds rectangles and circles from the algorithms. |
| DDA Line | Component | `ddaLine()` | Straight lines for the flagpole, the grille bars, the platform line, the flower stems and leaves. |
| Bresenham Line | Component | `bresenhamLine()` | Straight edges, borders, the footpath and the horizontal scan-lines of filled areas. |
| Midpoint Circle | Component | `midpointCircle()`, `circlePoints()` | Circles and arcs: the suns, the arch, the clouds and the flower petals. |
| Pixel Plotter | Component | `putPixel()` with `GL_POINTS` | Draws one pixel. The only drawing call in the file. |
| Console Log | Component | `startLog()`, `shouldLog()` | Prints the first five plotted points of selected runs, on the first frame only. |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Window and Display | Scene Parts | Draws the scene back to front | Function calls |
| Scene Parts | Shape Helpers, DDA Line, Bresenham Line, Midpoint Circle | Draws each part with the named algorithm | Function calls |
| Shape Helpers | Bresenham Line, Midpoint Circle | Fills rows and draws circles | Function calls |
| DDA Line, Bresenham Line, Midpoint Circle | Pixel Plotter | Plots every pixel | Function calls |
| DDA Line, Bresenham Line, Midpoint Circle | Console Log | Reports the points of logged runs | Function calls |
| Pixel Plotter | OpenGL and GLUT | Issues one `GL_POINTS` draw call per pixel | OpenGL |

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`

## Problem 2 Scene

The Simple Village Scenery is one C++ file. Its objects use OpenGL's built-in primitives through four small helpers. Objects that repeat or move use transforms.

```mermaid
flowchart TB
    display2["<b>Window and Display</b><br/>[Component: GLUT callbacks]<br/>Clears the window and draws the objects back to front"]
    subgraph p2Boundary ["Problem 2 Scene [Container: C++]"]
        objs["<b>Scene Objects</b><br/>[Component: C++ functions]<br/>Sky, ground, sun, clouds, mountains, houses, tree, river, boat and birds"]
        prim["<b>Primitive Helpers</b><br/>[Component: C++ functions]<br/>quad, triangle, circle and line wrappers"]
    end
    gl2["<b>OpenGL and GLUT</b><br/>[External System]"]

    display2 -->|"Draws each object using<br/>[function calls]"| objs
    objs -->|"Builds each shape from<br/>[function calls]"| prim
    objs -->|"Sets colours and moves objects using<br/>[glTranslatef and glScalef]"| gl2
    prim -->|"Issues GL_QUADS, GL_TRIANGLES, GL_POLYGON and GL_LINES calls to<br/>[OpenGL]"| gl2

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class display2,objs,prim c4component
    class gl2 c4external
    style p2Boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Window and Display | Component | GLUT callbacks: `main()`, `init()`, `display()` | Opens the 1000 by 600 window with a white background and draws the scene back to front. |
| Scene Objects | Component | C++ functions | `drawSky()`, `drawGround()`, `drawSun()`, `drawCloud()`, `drawMountain()`, `drawHouse()`, `drawTree()`, `drawRiver()`, `drawBoat()`, `drawBird()`. |
| Primitive Helpers | Component | `quad()`, `triangle()`, `circle()` (a 60-sided `GL_POLYGON`), `line()` | Thin wrappers around the OpenGL primitives. |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Window and Display | Scene Objects | Draws the objects in order | Function calls |
| Scene Objects | Primitive Helpers | Builds each shape | Function calls |
| Scene Objects | OpenGL and GLUT | Sets colours, and places and scales the houses, tree, clouds, boat and birds | `glTranslatef`, `glScalef`, `glColor3f` |
| Primitive Helpers | OpenGL and GLUT | Issues the drawing calls | OpenGL built-in primitives |

**Evidence:** `Problem2_Village_Scenery/village_scenery.cpp`

## Report Generator

The report generator is one Python file. It reads the console text, checks the sample points, builds the document and asks LibreOffice for the PDF.

```mermaid
flowchart TB
    entry["<b>Report Entry Point</b><br/>[Component: main]<br/>Sets the document properties and saves the DOCX"]
    subgraph rgBoundary ["Report Generator [Container: Python 3]"]
        reader["<b>Source and Output Reader</b><br/>[Component: read_runs, line_run, circle_run]<br/>Reads the console text and checks the first pixel of each logged line run"]
        builder["<b>Document Builder</b><br/>[Component: cover, problem1, problem2, closing]<br/>Writes the cover, sections, listings, figures and sample tables"]
    end
    dx["<b>python-docx</b><br/>[External System]"]
    lo2["<b>LibreOffice</b><br/>[External System]"]
    files2[("<b>Report files</b><br/>[Container: Report folder]<br/>Console text and PNG screenshots in, DOCX and PDF out")]

    entry -->|"Asks for the sections using<br/>[function calls]"| builder
    builder -->|"Gets the sample runs from<br/>[function calls]"| reader
    reader -->|"Reads the console text from<br/>[file read]"| files2
    builder -->|"Writes the DOCX using<br/>[Python API]"| dx
    entry -->|"Converts the DOCX to PDF using<br/>[soffice command]"| lo2
    entry -->|"Saves the DOCX and PDF into<br/>[file write]"| files2

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class entry,reader,builder c4component
    class files2 c4container
    class dx,lo2 c4external
    style rgBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Report Entry Point | Component | `main()` | Sets the document properties, saves the DOCX and calls LibreOffice. |
| Source and Output Reader | Component | `read_runs()`, `line_run()`, `circle_run()` | Reads the console text. Stops with a message if a logged line run starts at a different pixel from the one in `LINE_RUNS`. |
| Document Builder | Component | `cover()`, `problem1()`, `problem2()`, `closing()` and helpers | Writes the cover, the two problem sections with listings and screenshots, and the sample tables. |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Report Entry Point | Document Builder | Asks for the sections | Function calls |
| Document Builder | Source and Output Reader | Gets the sample runs | Function calls |
| Source and Output Reader | Report files | Reads the console text | File read |
| Document Builder | python-docx | Writes the DOCX | Python API |
| Report Entry Point | LibreOffice | Converts the DOCX to PDF | `soffice` command line |
| Report Entry Point | Report files | Saves the DOCX and PDF | File write |

**Evidence:** `tools/make_report.py`

## Containers without a component diagram

- No component diagram for Capture Harness: one 38-line file. It defines `saveFrameAndExit()`, includes the scene through `SCENE_FILE`, and redefines `glFlush()`.
- No component diagram for Build Script: one 29-line Bash file. Its `build_and_shoot()` function runs for each scene.
- No component diagram for Build and Report Files: a data store with no code.

**Evidence:** `tools/capture_frame.cpp`, `tools/build_and_capture.sh`
