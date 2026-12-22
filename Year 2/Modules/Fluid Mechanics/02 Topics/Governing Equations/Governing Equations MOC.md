---
tags: [moc, fluids-y2, governing-equations]
---
# Similarity and governing equations — map of content

← [[00 Fluids Home]]

Weeks: [[Fluids Week 06 - Similarity and Mass Conservation]] · [[Fluids Week 07 - Momentum and Energy Equations]]

```mermaid
flowchart TD
  M[Mass conserved] --> C[Conservation of Mass]
  N[Newton's 2nd law] --> NS[Navier-Stokes]
  E[1st law of thermodynamics] --> EN[Energy Equation]
  C --> S[5 equations for 3D flow]
  NS --> S
  EN --> S
  NS -->|"make dimensionless"| R[Reynolds number and similarity]
  NS -->|"no viscosity"| EU[Euler, then Bernoulli]
```

- [[Dimensional Analysis]]: Buckingham's $\pi$ theorem
- [[Dynamic Similarity]]: wind tunnel models, $Re$ and $M$
- [[Conservation of Mass]]: continuity in full
- [[Navier-Stokes Equations]]: momentum for a viscous fluid
- [[Energy Equation (Fluids)]]: first law for a fluid particle

> [!tip] Counting equations
> 3D compressible flow: continuity (1) + momentum (3) + energy (1) = 5. The unknowns are $u,v,w,p,\rho,T$, so the ideal gas law closes the set.
