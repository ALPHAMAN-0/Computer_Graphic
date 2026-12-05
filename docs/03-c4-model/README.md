# C4 model

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, like Google Maps. Each level answers a different question. The diagrams here are the only copy: [arc42](../02-arc42/README.md) links to them and does not repeat them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The suite as one box, its users and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The programs, tools and files inside the suite, and how they talk | Technical readers |
| 3 | [Component](03-component.md) | The main parts inside the two scenes and the report generator | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component | Not applicable here |
| + | [Deployment](05-deployment.md) | Where the programs are built and run | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Every box has a name, a type in brackets, a technology (for containers and components) and a one-line responsibility. Every arrow has a label that says what happens and how.

## Names used on every page

| Name | Type |
|------|------|
| Viewer | Person |
| Developer | Person |
| Computer Graphics Lab Suite | Software system |
| Problem 1 Scene | Container |
| Problem 2 Scene | Container |
| Capture Harness | Container |
| Build Script | Container |
| Report Generator | Container |
| Build and Report Files | Container (data store) |
| OpenGL and GLUT | External system |
| C++ Compiler | External system |
| Pillow | External system |
| python-docx | External system |
| LibreOffice | External system |

Evidence: `Problem1_Bangladesh_Tribute_Scene/bangladesh_tribute_scene.cpp`, `Problem2_Village_Scenery/village_scenery.cpp`, `tools/capture_frame.cpp`, `tools/build_and_capture.sh`, `tools/make_report.py`
