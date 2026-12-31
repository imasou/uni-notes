---
tags: [moc, som-y2, plane-stress]
---
# Plane stress and strain — map of content

← [[00 Strength of Materials Home]]

Weeks: [[SoM Week 02 - Strain and Principal Stresses]] · [[SoM Week 03 - Strain Gauges and Axial Bars]]

```mermaid
flowchart TD
  Q{What is given?} -->|"σx, σy, τxy and an angle"| T[Stress Transformation]
  Q -->|"σx, σy, τxy, want the worst case"| P[Principal Stresses]
  P --> M[Maximum Shear Stress]
  Q -->|"strain gauge readings"| R[Strain Rosettes]
  R --> E[Strain Transformation]
  E -->|"Hooke's law"| P
```

- [[Stress Transformation]]
- [[Principal Stresses]]
- [[Maximum Shear Stress]]
- [[Hooke's Law for Plane Stress]]
- [[Strain Transformation]]
- [[Strain Rosettes]]

> [!tip] One set of formulae
> Strain equations are the stress equations with $\sigma\to\varepsilon$ and $\tau_{xy}\to\gamma_{xy}/2$.
