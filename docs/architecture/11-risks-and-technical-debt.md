# 11. Risks and technical debt

Each item is seen in the code or the repository layout. Each has a suggested mitigation. Nothing here has been changed.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | A personal name is stored in the report script and written to the DOCX properties and the cover page. The repository is public. | `AUTHOR` constant in `tools/make_report.py`. | Confirm with the owner whether this is acceptable. If not, read the name from a command-line argument or a local file that is not committed. |
| R-02 | Build outputs are in the repository. Compiled programs and two 1.8 MB PPM images are in `build/`. No `.gitignore` file is present in the checkout. | Files in `build/`. | Add a `.gitignore` for `build/`, and remove these files from the tree in a separate change. |
| R-03 | The report script hard-codes scene coordinates to check sample points. Any change to those runs breaks the script until its constants are updated. | `LINE_RUNS` and `CIRCLE_RUNS` in `tools/make_report.py`. | Derive the expected points from the console output, or keep a note in the scene file that lists the report runs. |
| R-04 | The screenshot harness depends on a macro that renames `main` and redefines `glFlush`. A compiler or header change could break it without a clear error. | `tools/capture_frame.cpp`. | Add a comment that lists the assumptions. Check the build with each supported compiler. |
| R-05 | Platform builds are described in comments only. No test or CI job builds the programs on Windows, Linux or macOS. | Compile lines in the source comments. No workflow file. | Add a CI job that builds both programs on each platform, or a short build check script. |
| R-06 | The README is one line. It does not say how to build, which tools are needed, or what the outputs are. | `README.md`. | Add a short build and run section, and list the Python packages and LibreOffice. |
| R-07 | Each pixel is drawn with its own `glBegin()` and `glEnd()` pair. This is slow for larger windows (inferred from the code, not measured). | `putPixel()` in the Problem 1 source. | Batch the points into one `glBegin(GL_POINTS)` block per run, if performance matters. |
| R-08 | Helper functions such as `setColor()` and `putPixel()` are copied in each scene with different signatures. There is no shared module. | Both scene files. | Low priority. Accept the duplication for a course assignment, or move the helpers to a shared header. |
| R-09 | There are no automated tests. Checks are visual, plus the first-pixel check in the report script. | No test files. | Add a script that compares the console output with the expected sample points. |
| R-10 | The report files are binary and were not read for this documentation. Their content is not checked here. | `Report/Lab_Assignment_Report.docx` and `Report/Lab_Assignment_Report.pdf`. | Review the report by hand before submission. |
