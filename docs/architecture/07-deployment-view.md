# 7. Deployment view

## Deployment
The programs are not deployed. There is no server, container, cloud service or installer. Each user compiles the program on a desktop and runs it. The repository has no Dockerfile, no CI workflow, no package manifest and no `.gitignore` file in the checkout.

```mermaid
flowchart LR
    src["Source files in the repository"]
    cc["C++ compiler on the user machine"]
    exe["Program binary"]
    win["Window on the desktop"]
    src -->|compiled by| cc
    cc -->|produces| exe
    exe -->|opens| win
```

## Build and run

The build commands are in the source comments and in the report.

| Platform | Command given in the source comments |
|----------|--------------------------------------|
| Windows | Code::Blocks or MinGW with `-lfreeglut -lopengl32 -lglu32` |
| Linux | g++ with the Problem 1 file name, then `-lGL -lGLU -lglut`. The same for the Problem 2 file. |
| macOS | clang++ with the Problem 1 file name, then `-framework OpenGL -framework GLUT`. The same for the Problem 2 file. |

The build script for macOS and Linux is `tools/build_and_capture.sh`. Run it from the repository root. On macOS it adds `-DGL_SILENCE_DEPRECATION`. It writes the programs to `build/` and the output files to `Report/`. The scripts were not run for this document.

## Tools and their dependencies

| Tool | Needs |
|------|-------|
| `tools/build_and_capture.sh` | bash, `c++`, OpenGL and GLUT, Python 3 with Pillow |
| `tools/make_report.py` | Python 3 with python-docx and Pillow, LibreOffice (`soffice`) on the path |

The README does not list these requirements. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).

## Configuration
- No configuration file is used.
- The window size, the colours and the geometry are constants in the source files.
- Environment variable `SHOT`: read by the screenshot harness to choose the output path. The value is set by the build script for each run. No other environment variable is read.
- `SCENE_FILE` is a compile-time macro, not an environment variable. The build script sets it when it compiles the harness.
- The build script supports macOS and Linux only. Windows builds use the IDE steps in the source comments.
