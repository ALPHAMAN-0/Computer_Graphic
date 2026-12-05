---
status: accepted
date: 2026-11-18
decision-makers: project maintainers
---

# Generate the report from the source files and the console output

## Context and Problem Statement

The report must show both source files in full, two screenshots, and sample point tables taken from the program's console output. If these were copied by hand, the report would drift from the code after each change. How should the report be produced so that it matches the code?

## Decision Drivers

* Listings, screenshots and sample tables must match the current code
* The report must be rebuilt with one command
* A changed sample run should be noticed, not copied over silently

## Considered Options

* A Python script that builds a DOCX from the sources and the console output
* Writing the report by hand in a word processor
* Writing Markdown and converting it with pandoc

## Decision Outcome

Chosen option: "A Python script that builds a DOCX from the sources and the console output", because listings and tables then come from the files themselves, and the script can check the sample runs.

`tools/make_report.py` reads the two C++ scene files, `Report/problem1_console_output.txt` and the two PNG screenshots. It builds `Report/Lab_Assignment_Report.docx` with python-docx, then runs LibreOffice (`soffice`) to make `Report/Lab_Assignment_Report.pdf`. For the four logged line runs, the script stops if the first plotted pixel does not match the expected start point.

### Consequences

* Good, because listings, screenshots and sample tables match the current code after a rebuild.
* Good, because the first-pixel check catches some geometry changes early.
* Bad, because `LINE_RUNS` and `CIRCLE_RUNS` in the script hard-code coordinates from the scene. A change to those runs needs an edit to the script.
* Bad, because the script needs Python 3, python-docx and LibreOffice. The repository's README does not list them.

### Confirmation

Running `tools/make_report.py` after `tools/build_and_capture.sh` rebuilds the report. The script exits with a message when a logged run no longer starts at the expected pixel. No automated test covers this beyond that check (see [RTM](../05-rtm/README.md), NFR-05).

## Pros and Cons of the Options

### Writing the report by hand in a word processor

* Good, because the layout is fully under the author's control.
* Bad, because the listings and numbers must be copied again after each change (inferred).

### Writing Markdown and converting it with pandoc

* Good, because the source is plain text.
* Bad, because it needs another tool, and table layout and page breaks are harder to control (inferred).
* Bad, because the repository already uses python-docx (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `tools/make_report.py`, `Report/problem1_console_output.txt`, `Report/Lab_Assignment_Report.docx`. The date is the first commit that contains the evidence (2026-11-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.

The script has a constant that holds a personal name. The name is written into the DOCX core properties and the cover page. This is risk R-01 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md). The name is not copied into these docs.
