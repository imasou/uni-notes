---
tags: [maths2, numerical, theory]
week: 5
aliases: [First order, Second order, Stability]
---
# Order of accuracy and stability

Part of [[Numerical Methods MOC]] · [[Maths 2 Week 05 - Numerical Methods]] (L14–L15)

## Test problem $y'=y$, $y(0)=1$, exact $y(1)=e=2.718282$
| $h$ | Euler $y(1)$ | Euler error | Trapezium $y(1)$ | Trapezium error |
|---|---|---|---|---|
| 0.2 | 2.488320 | 0.229962 | 2.727413 | 0.009131 |
| 0.1 | 2.593742 | 0.124539 | 2.720551 | 0.002270 |
| 0.05 | 2.653298 | 0.064984 | 2.718848 | 0.000567 |
| 0.025 | 2.685064 | 0.033218 | 2.718423 | 0.000142 |
| 0.0125 | 2.701485 | 0.016797 | 2.718317 | 0.000035 |

> [!key] Order
> If error $\approx Ch^p$ the method has **order $p$**. On log–log axes error vs $h$ is a straight line of slope $p$.
> - Euler: halve $h$ → error halves → **first order**.
> - Trapezium: halve $h$ → error quarters → **second order**.

Exam phrasing: "comment on the effect of reducing the step size" → error roughly proportional to $h$ for Euler, so halving $h$ roughly halves the error (at the cost of twice as many steps).

## Stability
Circuit $i'=1000-100i$, $h=0.025$ ($100h=2.5$):
- Euler: $i_{n+1}=-1.5\,i_n+25$ — error multiplied by $1-100h=-1.5$ each step → **blows up**. Stable only if $|1-100h|<1$, i.e. $100h<2$ (cf. $hr<2$ for the logistic map in [[Euler's Method]]).
- Trapezium: $i_{n+1}=-\tfrac19 i_n+\tfrac{100}{9}$; amplification $\dfrac{1-50h}{1+50h}$ has modulus $<1$ for **every** $h>0$ → always stable.

General $y'=-ky$: Euler factor $1-hk$; trapezium factor $\dfrac{1-hk/2}{1+hk/2}$.

That's why implicit methods are popular despite the cost of solving for $y_{n+1}$: stiff problems (fast decay) need them.
