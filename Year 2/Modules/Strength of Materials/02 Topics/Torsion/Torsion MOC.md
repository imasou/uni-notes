---
tags: [moc, som-y2, torsion]
---
# Torsion — map of content

← [[00 Strength of Materials Home]]

Weeks: [[SoM Week 05 - Limit Load, Vessels and Torsion]] · [[SoM Week 06 - Power, Shafts and Beam Diagrams]]

```mermaid
flowchart TD
  Q{Circular shaft} -->|"power and speed given"| P["T = P/ω"]
  P --> S[Torsion Shear Stress]
  Q -->|"stress or diameter"| S
  Q -->|"rotation"| A[Angle of Twist]
  Q -->|"both ends fixed, or core + tube"| I[Statically Indeterminate Shafts]
```

- [[Torsion Shear Stress]]: $\tau=T\rho/I_p$, failure of twisted shafts
- [[Angle of Twist]]: $\varphi=T\ell/GI_p$
- [[Power Transmission]]: $P=T\omega$
- [[Statically Indeterminate Shafts]]: two fixed ends, composite shafts

> [!warning] Circular sections only
> These formulae assume plane sections stay plane, which is true for solid and hollow **circles** but not for squares or open sections.
