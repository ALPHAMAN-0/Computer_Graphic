# 1. Introduction and goals

## Purpose
The repository holds the code for a computer graphics mid-term lab assignment. It has two 2D scenes, each in one window:

- **Problem 1, Bangladesh Tribute Scene**: a flag, a Shaheed Minar, a footpath, clouds and flowers. Every line and circle is drawn by the DDA, Bresenham or Midpoint Circle algorithm, written by hand.
- **Problem 2, Simple Village Scenery**: a sky, a sun, clouds, mountains, two houses, a tree, a river, a boat and birds. Every shape uses OpenGL built-in primitives.

The repository also has tools that build the programs, save screenshots, and generate a report with source listings, screenshots and sample output.

The source of the requirements is the assignment document in the repository, `Assignment Problems and Instructions. (1).pdf`.

## Key features
- Two standalone C++ programs, one source file each.
- Hand-written DDA, Bresenham and Midpoint Circle code, with a labelled use for each part of the scene.
- Console output of the first five plotted points of several algorithm runs, for the report.
- Screenshot and report generation from the code, see [05-building-block-view.md](05-building-block-view.md).

## Quality goals
The goals are ordered by importance for this repository.

1. **Brief compliance**: every required element of both scenes is drawn, in one window, using the required algorithm or primitive.
2. **Algorithm clarity**: the algorithm behind each drawn part is easy to see in the code and in the output.
3. **Simplicity**: each program is one file with no third-party code and no build system.
4. **Reproducible report**: screenshots, console output and report can be rebuilt with the tools in `tools/`.

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner (student author) | Builds and submits both scenes and the report. |
| Course teacher (inferred) | Marks the work against the assignment document. |
| Readers of the public repository | Read the code and the report as a worked example. |
| Future maintainers | Change the scenes or the tools without breaking the report. |
