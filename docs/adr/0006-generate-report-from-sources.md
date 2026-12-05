# ADR-0006: Generate the report from the source files and the console output

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no file in the repository is dated.

## Context
The report must show both source files in full, two screenshots, and sample point tables taken from the program's console output. If these were copied by hand, the report could drift from the code after a change.

## Decision
`tools/make_report.py` reads the two C++ scene files, `Report/problem1_console_output.txt` and the two PNG screenshots. It builds `Report/Lab_Assignment_Report.docx` with python-docx, then runs LibreOffice (`soffice`) to make `Report/Lab_Assignment_Report.pdf`. The sample tables are checked against the console output. For the four logged line runs, the script stops if the first pixel does not match the expected start point.

## Alternatives Considered
### Alternative 1: Write the report by hand in a word processor
- **Pros**: Full control of layout.
- **Cons**: Code listings and numbers must be copied again after each change.
- **Why not**: (inferred) The script exists, so the report is rebuilt from the sources.

### Alternative 2: Write Markdown and convert with pandoc
- **Pros**: Plain text source.
- **Cons**: Needs another tool. Table layout and page breaks are harder to control.
- **Why not**: (inferred) The repository uses python-docx, and no Markdown report exists.

## Consequences
### Positive
- Listings, screenshots and sample tables match the current code after a rebuild.
- The first-pixel check catches some geometry changes early.

### Negative
- `LINE_RUNS` and `CIRCLE_RUNS` in the script hard-code coordinates from the scene. Any change to those runs needs an edit to the script.
- The script needs Python 3, python-docx, Pillow and LibreOffice. The README does not list them.

### Risks
- The script has an `AUTHOR` constant with a personal name. It is written into the DOCX core properties and the cover page. See [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
