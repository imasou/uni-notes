---
tags: [moc, odes, maths2-y2]
---
# ODEs — map of content

← [[00 Mathematics 2 Home]]

Weeks: [[Maths 2 Week 01 - ODE Refresher]] · also used in [[Maths 2 Week 06 - PDEs]] and [[Maths 2 Week 05 - Numerical Methods]]
HELM: 19.2 First order ODEs ([[19_2_first_order_odes.pdf]]), 19.3 Second order ODEs ([[19_3_second_order_odes.pdf]])

## First-order
```mermaid
flowchart TD
  Q{dy/dx = ?} -->|"f(x)g(y)"| S[Separation of variables]
  Q -->|"y' + f(x) y = g(x)"| I[Integrating factor]
  Q -->|"d/dx (f(x) y) = g(x)"| E[Exact: integrate directly]
  Q -->|"M dx + N dy = 0 with My = Nx"| P[Exact: find potential]
```
- [[ODE Terminology]]
- [[Newton's Law of Cooling]]
- [[Separation of Variables (ODEs)]]
- [[Exact Equations]]
- [[Integrating Factor]]
- [[RC Circuit High-Cut Filter]]

## Second-order (constant coefficients)
- [[Second-Order Linear ODEs]] — complementary function
- [[Particular Integrals]] — undetermined coefficients

## Related
- [[Solving ODEs with Laplace]] — alternative method, handles steps/impulses
- [[Euler's Method]] — numerical approach when no analytic solution
