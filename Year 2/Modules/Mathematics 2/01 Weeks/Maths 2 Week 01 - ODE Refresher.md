---
tags: [week, maths2-y2, odes]
week: 1
dates: 2026-10-01 – 2026-10-02
---
# Maths 2 Week 01 — ODE refresher

← [[00 Mathematics 2 Home]] · Next → [[Maths 2 Week 02 - Laplace Transform]]

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L1 (Thu 1 Oct) | Module details · Newton's law of cooling · terminology (order, linearity) · separation of variables · exact equations | [[Week_1_20261001-Refresher4iPad.pdf]] |
| L2 (Fri 2 Oct) | Exactness criterion $M_y = N_x$ · integrating factor · RL circuit · RC high-cut filter | [[Week_1_Part2_202601002-4-iPad.pdf]] |
| L3 (Fri 2 Oct) | 2nd-order constant-coefficient ODEs · auxiliary equation (3 cases) · particular integrals (Table B) · general solution | [[Week_1_Part3_20261002_4_iPad.pdf]] |

## Topics covered
- [[ODE Terminology]] — ODE, order, linear vs non-linear
- [[Newton's Law of Cooling]] — the motivating model
- [[Separation of Variables (ODEs)]] — $\frac{dy}{dx}=f(x)g(y)$
- [[Exact Equations]] — $\frac{d}{dx}(f(x)y)=g(x)$ and $M\,dx+N\,dy=0$
- [[Integrating Factor]] — $y'+f(x)y=g(x)$, I.F. $=e^{\int f\,dx}$
- [[RC Circuit High-Cut Filter]] — engineering application, $f_{hc}\approx159$ Hz
- [[Second-Order Linear ODEs]] — complementary function, auxiliary equation
- [[Particular Integrals]] — undetermined coefficients, Table B

## Key takeaways
> [!summary]
> - First check the *type* of first-order ODE: separable → separate; linear → integrating factor; already $\frac{d}{dx}(\ldots)$ → exact.
> - For $ay''+by'+cy=f(x)$: $y = y_{cf}+y_p$. $y_{cf}$ has **two** arbitrary constants, $y_p$ has **none**. Apply ICs **after** adding them.
> - Auxiliary equation $ak^2+bk+c=0$: distinct real / repeated / complex roots.
