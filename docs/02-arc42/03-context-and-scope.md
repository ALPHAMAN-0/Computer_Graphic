# 3. Context and scope

This section says who uses the suite, what it talks to, and where its border is.

## Business context

The system is a course assignment. A student builds two scenes and a report. A reader or grader opens the programs, looks at the output window, and reads the report. Nothing is sold, hosted or shared with other users by the system.

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Developer | Runs the build script and the report generator. | Binaries, screenshots, console text, DOCX and PDF report. |
| Viewer (grader or reader) | Runs the programs. | Windows showing the two scenes, and the report. |
| Course assignment | The required parts and rules. | Nothing at run time. It is the requirements source. |

## Technical context

The programs run on a desktop and call OpenGL through GLUT. The tools call the C++ compiler, Python and LibreOffice.

- **Diagram:** [C4 Level 1: System context](../03-c4-model/01-system-context.md).
- **Container view:** [C4 Level 2: Container](../03-c4-model/02-container.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| OpenGL and GLUT | OpenGL C API | In-process, to the window system |
| C++ compiler | Command line (`c++`) | Build script |
| Environment variable `SHOT` | Output path for the PPM image | Read by the Capture Harness |
| Pillow | Python API | Build script (PPM to PNG) |
| python-docx | Python API | Report generator (DOCX) |
| LibreOffice | Command line (`soffice --convert-to pdf`) | Report generator (PDF) |
| Report input files | Plain text (console output), PNG and C++ source | Read from `Report/` and `Problem*` folders |

## Scope

- **Inside the system:** the two scene programs, the screenshot harness, the build script, the report generator, and the files they write in `build/` and `Report/`.
- **Outside the system:** the operating system, the window system, the C++ compiler, OpenGL and GLUT, Python packages, LibreOffice, the course, and the grader.
- **Not done:** no network access, no database, no web service, no user accounts, no input handling in the scenes.

**Evidence:** `tools/build_and_capture.sh`, `tools/capture_frame.cpp`, `tools/make_report.py`, `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`
