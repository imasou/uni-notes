---
tags: [moc, fluids-y2, compressible]
---
# Compressible flow — map of content

← [[00 Fluids Home]]

Weeks: [[Fluids Week 10 - Compressible Flow]] · [[Fluids Week 11 - Isentropic Flow and Nozzles]]

```mermaid
flowchart TD
  Q{M above 0.3?} -->|no| B[Incompressible Bernoulli]
  Q -->|yes| A["Find a = √(γRT), then M"]
  A -->|"cone angle"| C["sin θ = 1/M"]
  A -->|"stagnation values"| I[Isentropic relations]
  A -->|"changing area"| N[Area rule and nozzles]
```

- [[Compressible Flow Basics]]: continuity, Euler and compressible Bernoulli
- [[Speed of Sound and Mach Cone]]
- [[Isentropic Relations]]: $p_0/p$, $\rho_0/\rho$, $T_0/T$
- [[Nozzles and Choked Flow]]: converging and converging–diverging nozzles

> [!warning] Temperatures in kelvin, always.
