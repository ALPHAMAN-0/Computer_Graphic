# 8. Crosscutting concepts

## Graphics model
- Coordinates are pixels. `gluOrtho2D()` maps the window to 0 to 1000 in x and 0 to 600 in y. The origin is the bottom-left corner.
- Problem 1 plots every pixel with `putPixel()`, which draws one `GL_POINTS` vertex. Lines and circles are built from those pixels.
- Problem 2 uses fixed-function OpenGL. Objects are placed with `glTranslatef()` and `glScalef()` inside `glPushMatrix()` and `glPopMatrix()`.
- Colours are set with `glColor3ub()` (Problem 1, 0 to 255) or `glColor3f()` (Problem 2, 0.0 to 1.0).

## Algorithms and their labels
- DDA, Bresenham and Midpoint Circle are used only in Problem 1. The file comment block lists the use of each algorithm for each part. Each draw call is also labelled in a comment or console title.
- Filled areas are horizontal Bresenham scan-lines. Filled circles join mirrored points with Bresenham lines.

## Drawing order
Later calls paint over earlier calls. The order in `display()` is part of the design. Problem 1 draws the ground first and the flag last. Problem 2 draws the sky first and the birds last.

## Console logging
- `startLog()` and `shouldLog()` in Problem 1 print the first five plotted points of selected runs.
- Logging happens only while `firstFrame` is true. Redraws print nothing.
- The output is for the report. It is not a debug log.

## Platform handling
- `#ifdef _WIN32` includes the Windows header. `#ifdef __APPLE__` includes the GLUT header from the Apple framework path. Other platforms include the GL folder version of the GLUT header.
- On macOS the build script adds `-DGL_SILENCE_DEPRECATION`.

## Error handling
- The scenes do not check for errors. They do not read files or input.
- The screenshot harness does not check the return value of `fopen()`. A bad `SHOT` path would fail without a clear message.
- `tools/make_report.py` stops with `SystemExit` when a logged line run starts at an unexpected pixel. Other errors are not caught.
- The report script checks the result of the LibreOffice call and prints the error text if the PDF was not made.

## Configuration
Constants are defined at the top of each scene file. There are no config files. See [07-deployment-view.md](07-deployment-view.md).

## Persistence
None in the scenes. The tools write PPM and PNG images, console text, DOCX and PDF files. All of these are generated files in `build/` or `Report/`.

## Security and privacy
- No authentication, authorisation, network access or user data in the scenes.
- No secrets were found in the repository. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) for a personal name stored in the report script.

## Testing
There is no automated test. The only check on output is the first-pixel check in `tools/make_report.py`, and visual review of the screenshots.

## Internationalisation
Window titles, console text and report text are in English only. No translation is used.

## Logging and monitoring
None, apart from the console output described above.
