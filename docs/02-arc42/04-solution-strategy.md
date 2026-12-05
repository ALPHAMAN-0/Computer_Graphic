# 4. Solution strategy

This section gives the main technology choices and how they meet the goals in section 1. Problem 1 teaches the algorithms, so it draws everything by hand. Problem 2 teaches OpenGL, so it uses the built-in primitives. The tools keep the report in step with the code.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and graphics API | C++ with OpenGL and GLUT, one file per program. Named by the assignment, and it builds on the three desktop platforms (flags in the comments). | [ADR-0002](../04-adr/0002-cpp-opengl-glut-for-graphics.md) |
| Lines and circles in Problem 1 | Hand-written DDA, Bresenham and Midpoint Circle. Every pixel goes through one plotting function, `putPixel()`. | [ADR-0003](../04-adr/0003-hand-written-line-and-circle-algorithms.md) |
| Shapes in Problem 2 | OpenGL built-in primitives. Repeated objects use `glPushMatrix()`, `glTranslatef()` and `glScalef()`. | [ADR-0004](../04-adr/0004-opengl-builtin-primitives-for-village-scene.md) |
| Screenshots without changing the scenes | A harness that includes the unchanged scene file through a macro, then saves the first frame. | [ADR-0005](../04-adr/0005-screenshot-capture-harness.md) |
| Report that matches the code | A Python script builds the DOCX from the sources and the console output, then LibreOffice makes the PDF. | [ADR-0006](../04-adr/0006-generate-report-from-sources.md) |
| Build without a build system | One Bash script calls `c++` for each program, then runs the harness. | [ADR-0007](../04-adr/0007-shell-script-build-without-build-system.md) |
| Functional suitability (goal 1) | Each part is one function, drawn in the order that makes later parts cover earlier ones. | [section 5](05-building-block-view.md), [RTM](../05-rtm/README.md) |
| Maintainability (goals 2 and 3) | Algorithm functions are named after the algorithm and labelled in comments. Geometry is in constants, with no configuration files. | [section 5](05-building-block-view.md), [section 8](08-crosscutting-concepts.md) |
| Reproducibility (goal 4) | One script builds, captures and saves the output. The report script checks the first pixel of four logged line runs. | [section 7](07-deployment-view.md), [section 10](10-quality-requirements.md) |
| Flat colours and no textures | Required by the assignment. Keeps the code short. | [section 2](02-architecture-constraints.md) |

The quality goals are in [section 1](01-introduction-and-goals.md). How the strategy meets them is in [section 10](10-quality-requirements.md).

**Evidence:** `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/capture_frame.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
