# University Notes

An [Obsidian](https://obsidian.md) vault of university study notes, organised by year and module.

## Structure

```
.
├── .obsidian/                     Shared vault settings (graph colours, attachment folder)
└── Year 2/
    ├── Year 2.md                  Year index
    └── Modules/
        └── Maths/                 Engineering Mathematics 2
            ├── 00 Home.md         Module home: course map, weekly schedule, topic index
            ├── 01 Weeks/          One note per teaching week
            ├── 02 Topics/         One note per concept, grouped by area
            │   ├── ODEs/
            │   ├── Laplace/
            │   ├── Numerical Methods/
            │   ├── PDEs/
            │   ├── Probability/
            │   └── Statistics/
            ├── 03 Formula Sheets/ Summaries of the exam formula sheets and tables
            ├── 04 Exam Prep/      Exam structure, checklist and worked solutions
            └── 05 Sources/        Index of source workbooks and slide decks
```

Topic folders each contain a map-of-content note (`… MOC.md`) that links the notes in that area.

## Maths (Year 2) contents

- **Part 1, differential equations:** first- and second-order ODEs, Laplace transforms (step and delta functions, convolution, transfer functions), numerical methods (Euler, trapezium), PDEs (heat, wave and Laplace's equations, separation of variables).
- **Part 2, probability and statistics:** probability rules and Bayes' theorem, discrete and continuous random variables, Binomial, Poisson, Exponential and Normal distributions, the central limit theorem, confidence intervals, acceptance sampling and reliability.

## Using the vault

1. Clone the repository.
2. In Obsidian, choose **Open folder as vault** and select the repository root.
3. Start from `Year 2/Year 2.md` or `Year 2/Modules/Maths/00 Home.md`.

Notes use Obsidian-flavoured Markdown: `[[wiki-links]]`, callouts, LaTeX maths (`$…$`, `$$…$$`) and Mermaid diagrams. They also render on GitHub, although wiki-links are not clickable there.

## Source PDFs

Lecture slides, HELM workbooks and formula sheets are copyrighted course materials, so they are excluded from the repository (`*.pdf` in `.gitignore`). Notes still link to them by file name. To restore those links locally, place the PDFs in `Year 2/Modules/Maths/05 Sources/` (any subfolder works, as Obsidian resolves links by file name).

## Adding a module or year

Create `Year N/Modules/<Module>/` with its own home note, and list it in the year's index note.
