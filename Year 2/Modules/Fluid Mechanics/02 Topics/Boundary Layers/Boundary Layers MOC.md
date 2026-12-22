---
tags: [moc, fluids-y2, boundary-layers]
---
# Boundary layers — map of content

← [[00 Fluids Home]]

Weeks: [[Fluids Week 08 - Boundary Layer Theory]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]]

```mermaid
flowchart TD
  Q{Boundary layer question} -->|"velocity profile given"| T[Integrate for δ*, θ and H]
  Q -->|"flat plate, find thickness or drag"| R{Laminar or turbulent?}
  R -->|laminar| L["Re^(-1/2) formulae"]
  R -->|turbulent| U["Re^(-1/5) formulae"]
  Q -->|"will it separate?"| S[Sign of dp/dx]
```

- [[Boundary Layer Basics]]: skin friction, form drag, $\tau_w$, $c_f$
- [[Displacement and Momentum Thickness]]: $\delta^*$, $\theta$ and $H$ from a profile
- [[Boundary Layer Equations]]: order-of-magnitude analysis
- [[Laminar, Turbulent and Transition]]: critical Reynolds number
- [[Flat Plate Boundary Layer]]: formulae and drag
- [[Flow Separation]]: pressure gradients and golf balls

Next: [[Viscous Flows MOC]]
