---
tags: [week, maths2-y2, numerical]
week: 5
dates: 2026-10-29 – 2026-10-30
---
# Maths 2 Week 05 — Numerical methods for IVPs

← [[Maths 2 Week 04 - Convolution and Transfer Functions]] · Next → [[Maths 2 Week 06 - PDEs]]

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L13 (Thu 29 Oct) | Initial value problems · Euler's method (explicit) · examples $y'=-y^2$, $y'=-1/(t+y)^2$ · UK population model | [[Week_5_L13_slides_20261029-ipad.pdf]] |
| L14 (Fri 30 Oct) | Logistic model and Euler iterates (convergence → period-2 → chaos) · accuracy: Euler is **first order** | [[Week_5_L14_slides_20261030_iPad.pdf]] |
| L15 (Fri 30 Oct) | Trapezium rule · trapezium method (implicit, **second order**) · LR circuit · stability | [[Week_5_L15_slides_20261030_ipad.pdf]] |

## Topics covered
- [[Initial Value Problems]]
- [[Euler's Method]]
- [[Trapezium Method]]
- [[Order of Accuracy and Stability]]

## Key takeaways
> [!summary]
> - Euler: $y_{n+1}=y_n+hf(t_n,y_n)$ — explicit, error $\propto h$.
> - Trapezium: $y_{n+1}=y_n+\tfrac h2\big(f_n+f_{n+1}\big)$ — implicit, error $\propto h^2$.
> - Halving $h$: Euler error ÷2, trapezium error ÷4.
> - Euler on $y'=-ky$ is stable only if $hk<2$; trapezium is stable for all $h>0$.
