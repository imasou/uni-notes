---
tags: [moc, fluids-y2, inviscid]
---
# Inviscid flow and measurement — map of content

← [[00 Fluids Home]]

Weeks: [[Fluids Week 02 - Atmosphere and Bernoulli]] · [[Fluids Week 03 - Momentum and Stream Function]] · [[Fluids Week 05 - Lift and Flow Measurement]]

```mermaid
flowchart TD
  Q{Steady flow problem} -->|"areas and speeds"| C[Continuity]
  Q -->|"pressure and speed along a streamline"| B[Bernoulli]
  Q -->|"force on a bend, plate or nozzle"| M[Force-momentum]
  C --> V[Venturi and orifice]
  B --> V
  B --> P[Pitot-static tube]
```

- [[Continuity Equation]]: mass in = mass out
- [[Bernoulli's Equation]]: energy per unit volume along a streamline
- [[Force-Momentum Equation]]: forces on pipe bends and jets
- [[Pitot-Static Tube]]: measuring velocity
- [[Venturi and Orifice Meters]]: measuring flow rate

Most exam-style problems use continuity **and** Bernoulli **and** momentum, in that order.
