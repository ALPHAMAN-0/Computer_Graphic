# 7. Deployment view

This section describes where the programs are built and run. The diagram is in [C4 deployment](../03-c4-model/05-deployment.md).

## Deployment

The programs are not deployed. There is no server, container, cloud service or installer. Each user compiles a program on a desktop and runs it. The repository has no Dockerfile, no CI workflow, no package manifest and no `.gitignore` file.

```mermaid
flowchart LR
    src["Source files in the repository"]
    cc["C++ compiler on the user machine"]
    exe["Program binary"]
    win["Window on the desktop"]
    src -->|"compiled by"| cc
    cc -->|"produces"| exe
    exe -->|"opens"| win
```

## Build and run

The build commands are in the source comments and in the report.

| Platform | Command given in the source comments |
|----------|--------------------------------------|
| Windows | Code::Blocks or MinGW with `-lfreeglut -lopengl32 -lglu32` |
| Linux | `g++` with the file name of the program, then `-lGL -lGLU -lglut`. The same for the other program. |
| macOS | `clang++` with the file name of the program, then `-framework OpenGL -framework GLUT`. The same for the other program. |

The build script for macOS and Linux is `tools/build_and_capture.sh`. Run it from the repository root. On macOS it adds `-DGL_SILENCE_DEPRECATION`. It writes the programs to `build/` and the output files to `Report/`. The scripts were not run for this document.

## Tools and their dependencies

| Tool | Needs |
|------|-------|
| `tools/build_and_capture.sh` | bash, `c++`, OpenGL and GLUT, Python 3 with Pillow |
| `tools/capture_frame.cpp` | Compiled by the build script with the GLUT header |
| `tools/make_report.py` | Python 3 with python-docx, LibreOffice (`soffice`) on the path |

The README is one line and does not list these requirements. See [section 11](11-risks-and-technical-debt.md), R-06.

## Environments

Only one environment is visible: the developer's desktop. There is no preview, staging or production environment.

## Configuration

- No configuration file is used.
- The window size, the colours and the geometry are constants in the source files.
- Environment variable `SHOT`: read by the Capture Harness to choose the output path. If it is not set, the harness writes `frame.ppm`. The build script sets it for each run.
- `SCENE_FILE` is a compile-time macro, not an environment variable. The build script sets it when it compiles the harness.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `SHOT` | Path of the PPM image written by the Capture Harness | No (defaults to `frame.ppm`) |

**Evidence:** `tools/build_and_capture.sh`, `tools/capture_frame.cpp`, `tools/make_report.py`, `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (compile lines), `Problem2_Village_Scenery/village_scenery.cpp` (compile lines)
