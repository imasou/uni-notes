---
tags: [moc, som-y2, buckling]
---
# Buckling — map of content

← [[00 Strength of Materials Home]]

Weeks: [[SoM Week 08 - Castigliano and Buckling]] · [[SoM Week 09 - Buckling Design]]

```mermaid
flowchart TD
  A[Column in compression] --> B[End conditions: buckling length]
  B --> C["Slenderness: buckling length ÷ radius of gyration"]
  C --> D{Compare with λ0}
  D -->|"λ ≥ λ0"| E[Elastic: Euler]
  D -->|"λ1 < λ < λ0"| P["Plastic: a − bλ"]
  D -->|"λ ≤ λ1"| Y[Yielding, no buckling]
```

- [[Euler Buckling]]: derivation of $P_{cr}$
- [[Buckling Length and End Conditions]]
- [[Slenderness and Plastic Buckling]]: when Euler is valid
- [[Buckling Design]]: factor of safety and sizing
