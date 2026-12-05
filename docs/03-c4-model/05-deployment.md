# C4 deployment: where the programs are built and run

The programs are not deployed to a server or to the cloud. Each developer builds them on a desktop, and each viewer runs the result on a desktop. The diagram shows the build and run places that the repository's files and comments describe. Production hosting does not exist. The Windows node is described only by the compile lines in the source comments, and was not built for this page (inferred).

```mermaid
flowchart TB
    subgraph devbox ["Developer machine [Deployment node: macOS or Linux desktop]"]
        build["<b>Build Script</b><br/>[Container: Bash]<br/>Run from the repository root"]
        bin1["<b>Problem 1 program</b><br/>[Artifact: build/problem1]<br/>Opens the Bangladesh scene window"]
        bin2["<b>Problem 2 program</b><br/>[Artifact: build/problem2]<br/>Opens the village scene window"]
        out[("<b>Report files</b><br/>[Container: Report folder]<br/>Screenshots, console text, DOCX and PDF")]
    end
    subgraph winbox ["Windows desktop [Deployment node: IDE build]"]
        winbin["<b>Problem 1 and Problem 2 programs</b><br/>[Artifact: built with the source comment lines]<br/>Built by hand in Code::Blocks or MinGW (inferred)"]
    end

    build -->|"Compiles and writes<br/>[c++ command]"| bin1
    build -->|"Compiles and writes<br/>[c++ command]"| bin2
    build -->|"Writes screenshots and console text<br/>[file write]"| out

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class build,out c4container
    class bin1,bin2,winbin c4artifact
    style devbox fill:none,stroke:#444444
    style winbox fill:none,stroke:#444444
```

Legend: the dashed white boxes are build artifacts. They are compiled programs that run on a desktop.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | macOS or Linux desktop | Builds and runs the programs, and builds the report. |
| Windows desktop | Deployment node | Code::Blocks or MinGW | Builds and runs the programs by the IDE steps in the source comments (inferred). |
| Build Script | Container | Bash | Runs the compile, capture and conversion steps. |
| Problem 1 program, Problem 2 program | Artifact | Native binary | Open a window and draw one scene each. |
| Report files | Container (data store) | Folder `Report/` | Holds the screenshots, console text, DOCX and PDF. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Build Script | Problem 1 program, Problem 2 program | Compiles and writes the binaries to `build/` | c++ command line |
| Build Script | Report files | Writes screenshots and console text to `Report/` | file write |

**Evidence:** `tools/build_and_capture.sh`, `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp` (compile lines in the header comment), `Problem2_Village_Scenery/village_scenery.cpp` (compile lines in the header comment), `build/`, `Report/`
