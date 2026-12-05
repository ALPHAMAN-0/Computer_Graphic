# 3. Context and scope

## Business context
The system is a course assignment. A student builds two scenes and a report. A reader or grader opens the programs, looks at the output window, and reads the report. Nothing is sold, hosted or shared with other users by the system.

| Partner | Input to the system | Output from the system |
|---------|--------------------|------------------------|
| Student or grader | Runs the programs and the build script. | Windows showing the scenes. Console output. Screenshots, DOCX and PDF report. |
| Course assignment | The required parts and rules. | Nothing at run time. Used as the requirements source. |

## Technical context
The programs run on a desktop. They call the OpenGL library through GLUT. The tools call the C++ compiler, Python and LibreOffice.

```mermaid
flowchart LR
    user["Student or grader"]
    p1["Problem 1 program"]
    p2["Problem 2 program"]
    build["tools build_and_capture.sh"]
    harness["tools capture_frame.cpp"]
    report["tools make_report.py"]
    gl["OpenGL and GLUT window"]
    cc["C++ compiler c++ or clang++"]
    pil["Python Pillow"]
    docx["python-docx"]
    soffice["LibreOffice soffice"]
    user -->|runs| p1
    user -->|runs| p2
    user -->|runs| build
    user -->|runs| report
    p1 -->|draws in| gl
    p2 -->|draws in| gl
    build -->|compiles| cc
    build -->|compiles harness| harness
    build -->|converts PPM to PNG| pil
    report -->|writes DOCX| docx
    report -->|converts to PDF| soffice
```

## External interfaces

| Interface | Used by | Notes |
|-----------|---------|-------|
| OpenGL and GLUT (or freeglut) | Both programs | Window, redraw callback, drawing calls. |
| Environment variable `SHOT` | Screenshot harness | Output path for the PPM file. Only the name is documented here. |
| Command line of the C++ compiler | Build script | Always adds `-Wall`. Adds `-DGL_SILENCE_DEPRECATION` on macOS. |
| Files in `Report/` | Report script | Reads the console output and the PNG screenshots. |

No network access, database, web service or authentication is used.
