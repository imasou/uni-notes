---
tags: [som, bending, method, exam]
week: 6
aliases: [SFD, BMD, Bending moment, Shear force]
---
# Shear force and bending moment diagrams

Part of [[Bending MOC]] · [[SoM Week 06 - Power, Shafts and Beam Diagrams]] · L19

> [!key] Rules ($w$ downwards positive)
> $$\frac{dV}{dx}=-w,\qquad\frac{dM}{dx}=V,\qquad\frac{d^2M}{dx^2}=-w$$

Using the part to the **left** of the cut, $V$ = sum of upward forces, and $M$ = sum of moments that cause sagging.

| Load at $x$ | $V$ | $M$ |
|---|---|---|
| None | constant | straight line |
| Uniform $w$ | slope $-w$ | parabola |
| Point force $F$ down | jumps down by $F$ | kink |
| Concentrated moment | no change | jumps by $M_0$ (up if clockwise) |
| Free or pinned end, no moment applied | | $M=0$ |

$M$ is largest where $V=0$ or changes sign.

## Recipe
1. Reactions.
2. Cut once in each region between load changes and write $V(x)$ and $M(x)$.
3. Find where $V=0$ and evaluate $M$ there.
4. Check: slopes, jumps, and both diagrams closing to zero at the end.

## Standard results
| Beam | $M_{max}$ |
|---|---|
| Simply supported, $F$ at $a$ from one end | $\dfrac{Fa(\ell-a)}\ell$ ($F\ell/4$ at mid-span) |
| Simply supported, uniform $w$ | $\dfrac{w\ell^2}8$ |
| Cantilever, end load | $-F\ell$ at the wall |
| Cantilever, uniform $w$ | $-\dfrac{w\ell^2}2$ at the wall |

## Worked example: overhanging beam
A pin at $x=0$, roller B at 4 m, free end at 5 m. $w=10$ kN/m over the first 2 m, an anticlockwise 10 kN m moment at 3 m, and 10 kN down at the free end.

- Moments about A: $4R_B-20(1)-10(5)+10=0$, so $R_B=15$ and $R_A=15$ kN

| Region (m) | $V$ (kN) | $M$ (kN m) |
|---|---|---|
| 0–2 | $15-10x$ | $15x-5x^2$ |
| 2–3 | $-5$ | $20-5x$ |
| 3–4 | $-5$ | $10-5x$ |
| 4–5 | $+10$ | $-10(5-x)$ |

- $V=0$ at $x=1.5$ m: $\boxed{M=+11.25\text{ kN m}}$ (sagging)
- Over B: $\boxed{M=-10\text{ kN m}}$ (hogging)

> [!warning]
> For a T-section check **both** peaks, because the far fibre goes from compression to tension when the sign of $M$ changes.

Related: [[Internal Forces]], [[Bending Stress]]
