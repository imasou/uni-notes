# University Notes

An [Obsidian](https://obsidian.md) vault of university study notes, organised by year and module.

## Structure

```
.
├── .obsidian/                     Shared vault settings (graph colours, attachment folder)
└── Year 2/
    ├── Year 2.md                  Year index
    └── Modules/
        ├── Mathematics 2/         Engineering Mathematics 2
        │   ├── 00 … Home.md       Module home: course map, weekly schedule, topic index
        │   ├── 01 Weeks/          One note per week
        │   ├── 02 Topics/         One note per concept, grouped by area
        │   ├── 03 Formula Sheets/ Summaries of the exam formula sheets and tables
        │   ├── 04 Exam Prep/      Exam structure, checklist and worked solutions
        │   └── 05 Sources/        Index of source workbooks and slide decks
        ├── Fluid Mechanics/       Engineering Fluid Mechanics (same layout)
        └── Strength of Materials/ Principles and Applications of Strength of Materials (same layout)
```

Topic folders each contain a map-of-content note (`… MOC.md`) that links the notes in that area.

## Mathematics 2 (Year 2) contents

- **Part 1, differential equations:** first- and second-order ODEs, Laplace transforms (step and delta functions, convolution, transfer functions), numerical methods (Euler, trapezium), PDEs (heat, wave and Laplace's equations, separation of variables).
- **Part 2, probability and statistics:** probability rules and Bayes' theorem, discrete and continuous random variables, Binomial, Poisson, Exponential and Normal distributions, the central limit theorem, confidence intervals, acceptance sampling and reliability.

## Fluid Mechanics (Year 2) contents

Fluid statics and the standard atmosphere, Bernoulli and force–momentum, potential flow and lift, flow measurement, dimensional analysis and similarity, Navier–Stokes and energy equations, boundary layers and drag, Couette and Poiseuille flow, and compressible flow.

## Strength of Materials (Year 2) contents

Stress, strain and Hooke's law, plane stress and strain transformation, tension and compression (indeterminate, thermal, impact and plastic behaviour, thin-walled vessels), torsion, bending and beam deflection, buckling, and triaxial stress.

## Using the vault

1. Clone the repository.
2. In Obsidian, choose **Open folder as vault** and select the repository root.
3. Start from `Year 2/Year 2.md`, which links to each module's home note.

Notes use Obsidian-flavoured Markdown: `[[wiki-links]]`, callouts, LaTeX maths (`$…$`, `$$…$$`) and Mermaid diagrams. Read them in Obsidian. GitHub shows most of the text, but wiki-links are not clickable there, some maths is garbled (for example `\,` appears as a comma and `\{ \}` braces disappear) and custom callouts, including hidden solutions, show as plain text.

## Source PDFs

Lecture slides, HELM workbooks and formula sheets are copyrighted course materials, so they are excluded from the repository (`*.pdf` in `.gitignore`). Notes still link to them by file name. To restore those links locally, place the PDFs in the module's `05 Sources/` folder (any subfolder works, as Obsidian resolves links by file name). Each module's sources note lists or points to the file names its links expect.

## Licence

The original notes in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence](LICENSE) (CC BY-NC-SA 4.0).

The licence covers the original notes only. Course PDFs (lecture slides, HELM workbooks and formula sheets) and any wording, figures or other material quoted or reproduced from them remain under their owners' copyright. See [Source PDFs](#source-pdfs).

## Adding a module or year

Create `Year N/Modules/<Module>/` with its own home note, and list it in the year's index note. Note names must be unique across the vault, so prefix generic ones with the module (for example `Fluids Exam Checklist`).
