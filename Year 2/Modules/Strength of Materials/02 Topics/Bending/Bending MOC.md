---
tags: [moc, som-y2, bending]
---
# Bending — map of content

← [[00 Strength of Materials Home]]

Weeks: [[SoM Week 06 - Power, Shafts and Beam Diagrams]] · [[SoM Week 07 - Bending Stress and Deflection]] · [[SoM Week 08 - Castigliano and Buckling]]

```mermaid
flowchart TD
  B[Beam] --> V[Draw V and M diagrams]
  V --> A[Section: centroid, I, Q]
  A --> S["Bending stress: My/I"]
  A --> T["Shear stress: VQ/Ib"]
  V --> D{Deflection?}
  D -->|"whole curve"| I[Integrate twice]
  D -->|"standard loads"| U[Superposition]
  D -->|"one point, frames, trusses"| C[Castigliano]
  D -->|"too many supports"| X[Statically indeterminate]
```

- [[Area Properties]]: $Q$, centroid, $I$, parallel axis theorem
- [[Shear Force and Bending Moment Diagrams]]
- [[Bending Stress]]: $\sigma=My/I$
- [[Shear Stress in Beams]]: $\tau=VQ/Ib$, combined stress
- [[Beam Deflection by Integration]]
- [[Superposition and Standard Deflections]]
- [[Castigliano's Theorem]]
- [[Statically Indeterminate Beams]]

This is the longest topic: eight lectures.
