# C4 Level 2: Container, Computer Graphics Lab Suite

This diagram opens the suite box. It shows the two scene programs, the screenshot tools, the report generator and the folders they write. It is for technical readers.

```mermaid
flowchart TB
    viewer(["<b>Viewer</b><br/>[Person]"])
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["Computer Graphics Lab Suite [Software System]"]
        p1["<b>Problem 1 Scene</b><br/>[Container: C++ with OpenGL and GLUT]<br/>Draws the Bangladesh Tribute Scene with hand-written line and circle algorithms"]
        p2["<b>Problem 2 Scene</b><br/>[Container: C++ with OpenGL and GLUT]<br/>Draws the Simple Village Scenery with OpenGL built-in primitives"]
        harness["<b>Capture Harness</b><br/>[Container: C++ with GLUT macros]<br/>Includes a scene and saves its first frame as a PPM image"]
        build["<b>Build Script</b><br/>[Container: Bash]<br/>Compiles both scenes, captures them and saves the console output"]
        report["<b>Report Generator</b><br/>[Container: Python 3]<br/>Builds the DOCX report from the sources and the console output"]
        files[("<b>Build and Report Files</b><br/>[Container: folders build and Report]<br/>Binaries, PPM and PNG images, console text, DOCX and PDF")]
    end
    gl["<b>OpenGL and GLUT</b><br/>[External System]"]
    cc["<b>C++ Compiler</b><br/>[External System]"]
    pil["<b>Pillow</b><br/>[External System]"]
    dx["<b>python-docx</b><br/>[External System]"]
    lo["<b>LibreOffice</b><br/>[External System]"]

    viewer -->|"Runs and views the scene windows<br/>[GLUT]"| p1
    viewer -->|"Runs and views the scene windows<br/>[GLUT]"| p2
    dev -->|"Runs<br/>[bash]"| build
    dev -->|"Runs<br/>[python3]"| report
    p1 -->|"Draws shapes using<br/>[OpenGL calls]"| gl
    p2 -->|"Draws shapes using<br/>[OpenGL calls]"| gl
    build -->|"Compiles the scenes and the harness using<br/>[c++ command]"| cc
    build -->|"Runs the harness, which writes a PPM image<br/>[process]"| harness
    harness -->|"Includes the unchanged scene at compile time<br/>[SCENE_FILE macro]"| p1
    harness -->|"Includes the unchanged scene at compile time<br/>[SCENE_FILE macro]"| p2
    build -->|"Writes binaries, PPM, PNG and console text<br/>[file write]"| files
    build -->|"Converts PPM to PNG using<br/>[Python imaging]"| pil
    report -->|"Reads the scene sources, console text and PNG images<br/>[file read]"| files
    report -->|"Writes the DOCX and PDF report into<br/>[file write]"| files
    report -->|"Builds the DOCX using<br/>[Python API]"| dx
    report -->|"Converts the DOCX to PDF using<br/>[soffice command]"| lo

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class viewer,dev c4person
    class p1,p2,harness,build,report,files c4container
    class gl,cc,pil,dx,lo c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Viewer | Person | Desktop | Runs the programs and looks at the windows. |
| Developer | Person | Desktop, shell | Runs the build script and the report generator. |
| Problem 1 Scene | Container | C++, OpenGL and GLUT | Draws the Bangladesh Tribute Scene, prints the first five plotted points of selected runs. |
| Problem 2 Scene | Container | C++, OpenGL and GLUT | Draws the Simple Village Scenery with built-in primitives. |
| Capture Harness | Container | C++, GLUT macros | Is compiled with one scene at a time, reads back the first frame and writes it as a PPM image. |
| Build Script | Container | Bash | Builds both scenes and the harness, captures the frames, converts them and saves the console output. |
| Report Generator | Container | Python 3 | Builds the DOCX report and asks LibreOffice for the PDF copy. |
| Build and Report Files | Container (data store) | Folders `build/` and `Report/` | Holds the binaries, images, console text and report files. |
| OpenGL and GLUT | External system | OpenGL, GLUT or freeglut | Window, display callback and drawing. |
| C++ Compiler | External system | clang++ or g++ | Compiles the C++ files. |
| Pillow | External system | Python library | Converts PPM images to PNG. Used by the build script only. |
| python-docx | External system | Python library | Writes the DOCX file. |
| LibreOffice | External system | `soffice` command | Converts DOCX to PDF. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Viewer | Problem 1 Scene, Problem 2 Scene | Runs the programs and views the windows | GLUT window |
| Developer | Build Script, Report Generator | Runs them from the repository root | bash, python3 |
| Problem 1 Scene, Problem 2 Scene | OpenGL and GLUT | Draws the scene | OpenGL calls |
| Build Script | C++ Compiler | Compiles the programs | c++ command line |
| Build Script | Capture Harness | Runs the harness once per scene | process |
| Capture Harness | Problem 1 Scene, Problem 2 Scene | Includes the scene source unchanged | `SCENE_FILE` macro at compile time |
| Build Script | Build and Report Files | Writes binaries, PPM images, PNG images and console text | file write |
| Build Script | Pillow | Converts PPM to PNG | Python imaging library |
| Report Generator | Build and Report Files | Reads the scene sources, console text and PNG images, and writes the DOCX and PDF | file read and write |
| Report Generator | python-docx | Builds the DOCX | Python API |
| Report Generator | LibreOffice | Converts the DOCX to PDF | `soffice` command line |

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/capture_frame.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
