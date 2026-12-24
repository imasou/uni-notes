---
tags: [week, maths2-y2, laplace]
week: 2
dates: 2026-10-08 – 2026-10-09
---
# Maths 2 Week 02 — Laplace transform

← [[Maths 2 Week 01 - ODE Refresher]] · Next → [[Maths 2 Week 03 - Laplace for ODEs and Systems]]

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L4 (Thu 8 Oct) | Causal functions · unit step $u(t)$ · switching functions on/off · definition of $\mathcal{L}$ | [[Week_2_L1_20261008-L4ipad.pdf]] |
| L5 (Fri 9 Oct) | Repetition of $\mathcal{L}$ · transforms of standard functions · properties (linearity, shift theorems, derivatives) · inverse transform | [[Week_2_L2_20261009-L5ipad.pdf]] |
| L6 (Fri 9 Oct) | Impulse as limit of pulses · Dirac delta $\delta(t-d)$ · sifting property · $\mathcal{L}\{\delta(t-d)\}=e^{-sd}$ | [[Week_2_L3_20261008-L6ipad.pdf]] |
| Handout | Partial fractions (linear, repeated, irreducible quadratic factors) | [[2026-PartialFractions.pdf]] |

## Topics covered
- [[Heaviside Step Function]] — causal functions, $u(t-a)$, pulses
- [[Laplace Transform]] — definition, table, properties, inverse
- [[Partial Fractions]] — needed for every inverse transform
- [[Dirac Delta Function]] — impulse, sifting property

## Key takeaways
> [!summary]
> - $\mathcal{L}\{f(t)\} = F(s)=\int_0^\infty f(t)e^{-st}\,dt$.
> - **First shift**: $e^{-at}f(t) \leftrightarrow F(s+a)$. **Second shift**: $f(t-a)u(t-a)\leftrightarrow e^{-as}F(s)$.
> - Inverse transforms = partial fractions + table lookup.
> - $\int f(t)\delta(t-d)\,dt=f(d)$; $\mathcal{L}\{\delta(t-d)\}=e^{-sd}$, $\mathcal{L}\{\delta(t)\}=1$.
