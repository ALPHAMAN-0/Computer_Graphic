# C4 Level 1: System context, Computer Graphics Lab Suite

This diagram shows the suite as one box, the two people who use it, and the external systems it depends on. It is for everyone.

```mermaid
flowchart TB
    viewer(["<b>Viewer</b><br/>[Person]<br/>Runs the scenes and reads the report"])
    dev(["<b>Developer</b><br/>[Person]<br/>Builds the programs and rebuilds the report"])
    suite["<b>Computer Graphics Lab Suite</b><br/>[Software System]<br/>Two OpenGL scenes, screenshot tools and a report"]
    gl["<b>OpenGL and GLUT</b><br/>[External System]<br/>Window, event loop and drawing calls"]
    cc["<b>C++ Compiler</b><br/>[External System]<br/>Compiles the programs with c++"]
    lo["<b>LibreOffice</b><br/>[External System]<br/>Converts the DOCX report to PDF"]

    viewer -->|"Views the scenes in a window<br/>[GLUT]"| suite
    dev -->|"Runs the build script and the report generator<br/>[bash and python3]"| suite
    suite -->|"Draws the scenes using<br/>[C API]"| gl
    suite -->|"Compiles the scenes and the harness using<br/>[command line]"| cc
    suite -->|"Converts the report to PDF using<br/>[command line]"| lo

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class viewer,dev c4person
    class suite c4system
    class gl,cc,lo c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Viewer | Person | Desktop | Runs the two programs and looks at the windows. Reads the report. |
| Developer | Person | Desktop, shell | Builds the programs, takes the screenshots and rebuilds the report. |
| Computer Graphics Lab Suite | Software system | C++, Bash, Python | Draws two 2D scenes and builds the screenshots and the report from them. |
| OpenGL and GLUT | External system | OpenGL, GLUT or freeglut | Opens the window, runs the display callback and draws the shapes. |
| C++ Compiler | External system | clang++ or g++ (Windows: MinGW or Code::Blocks) | Compiles each scene and the harness. |
| LibreOffice | External system | `soffice` command | Converts the DOCX report to PDF. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Viewer | Computer Graphics Lab Suite | Runs the programs and views the scene windows | GLUT window |
| Developer | Computer Graphics Lab Suite | Runs the build script and the report generator | bash, python3 |
| Computer Graphics Lab Suite | OpenGL and GLUT | Draws the scenes | OpenGL C API |
| Computer Graphics Lab Suite | C++ Compiler | Compiles the scenes and the harness | command line |
| Computer Graphics Lab Suite | LibreOffice | Converts the report to PDF | command line |

No network connection, database or user account is used. The assignment document in the repository is the source of the requirements, not a runtime system.

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
