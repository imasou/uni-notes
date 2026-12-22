---
tags: [moc, fluids-y2, viscous]
---
# Exact viscous flows — map of content

← [[00 Fluids Home]]

Weeks: [[Fluids Week 09 - Transition, Drag and Viscous Flows]]

```mermaid
flowchart TD
  Q{Steady laminar parallel flow} -->|"plates, one moving, no dp/dx"| C["Couette: straight line"]
  Q -->|"fixed plates, dp/dx"| P["Plane Poiseuille: max = 1.5 mean"]
  Q -->|"round pipe, dp/dx"| H["Hagen-Poiseuille: max = 2 mean"]
```

- [[Couette Flow]]
- [[Plane Poiseuille Flow]]
- [[Hagen-Poiseuille Flow]]

> [!tip] Same four steps every time
> 1. Only one velocity component, so continuity says it does not change along the flow.
> 2. The acceleration terms vanish, leaving pressure gradient = viscous term.
> 3. Integrate twice.
> 4. Apply no slip (and finite velocity at $r=0$ in a pipe).
