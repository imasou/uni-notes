---
tags: [week, maths2-y2, pdes]
week: 6
dates: 2026-11-05 – 2026-11-10
---
# Maths 2 Week 06 — Partial differential equations

← [[Maths 2 Week 05 - Numerical Methods]] · Next → [[Maths 2 Week 07 - Probability]]

> [!warning] Assessment
> Worksheet 1 (multiple choice, Canvas) — Week 6, 10% of module.

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L16 (Thu 5 Nov) | What a PDE is · ODE recap needed for PDEs ($y''\mp n^2y=0$) · verifying solutions | [[Week_6_L16_20261105_ipad.pdf]] |
| L17 (Fri 6 Nov) | The big three: Laplace, heat, wave · vibrating string derivation assumptions · initial and boundary conditions | [[Week_6_L17_20261106_ipad.pdf]] |
| L18 (Tue 10 Nov) | Separation of variables for heat, wave, Laplace · worked heat-equation problem · direct integration | [[Week_6_L18_20261110_iPad.pdf]] |

## Topics covered
- [[PDE Basics]]
- [[Heat Equation]] · [[Wave Equation]] · [[Laplace's Equation]]
- [[Separation of Variables (PDEs)]]
- [[Direct Integration (PDEs)]]

## Key takeaways
> [!summary]
> - Try $u=X(x)T(t)$ → divide → each side equals a separation constant → two ODEs.
> - Sign of the separation constant is chosen so that the boundary conditions give non-trivial (oscillatory in $x$) solutions.
> - Heat: $u = \sum B_n \sin\frac{n\pi x}{L}e^{-k n^2\pi^2 t/L^2}$. Wave: $u = \sum \sin\frac{n\pi x}{L}\left(A_n\cos\frac{n\pi ct}{L}+B_n\sin\frac{n\pi ct}{L}\right)$.
