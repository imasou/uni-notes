---
tags: [week, maths2-y2, laplace, odes]
week: 3
dates: 2026-10-15 – 2026-10-16
---
# Maths 2 Week 03 — Laplace for ODEs and systems

← [[Maths 2 Week 02 - Laplace Transform]] · Next → [[Maths 2 Week 04 - Convolution and Transfer Functions]]

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L7 (Thu 15 Oct) | Recap of delta function · RC circuit charging $R\dot q + q/C = v_0$ solved by Laplace | [[Week_3_L7_slides20261015-W3L1-ipad.pdf]] |
| L8 (Fri 16 Oct) | Higher-order ODEs by Laplace · damped spring hit by a pulse · intro to systems | [[Week_3_L8_slides20261016-L8.pdf]] |
| L9 (Fri 16 Oct) | Systems of ODEs · Cramer's rule in the $s$-domain · coupled RL circuit ($i_1,i_2\to500$) · coupled masses (two harmonic modes) | [[Week_3_L9_slides_20261016.pdf]] |

## Topics covered
- [[Solving ODEs with Laplace]] — the 3-step method, derivative rule, ICs built in
- [[Systems of ODEs]] — transform each equation, solve the algebra with Cramer's rule, invert

## Key takeaways
> [!summary]
> - $\mathcal{L}\{y'\}=sY-y(0)$, $\mathcal{L}\{y''\}=s^2Y-sy(0)-y'(0)$ — initial conditions enter automatically.
> - Discontinuous/impulsive forcing ($u(t-a)$, $\delta(t-a)$) is where Laplace beats undetermined coefficients.
> - For systems: algebraic simultaneous equations in $X(s),Y(s)$ → Cramer's rule → partial fractions → invert.
