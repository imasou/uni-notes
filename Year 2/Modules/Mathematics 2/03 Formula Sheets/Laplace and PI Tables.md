---
tags: [formula-sheet, laplace, odes, exam, maths2-y2]
---
# Laplace transform and particular integral tables

Part of [[Maths 2 Formula Sheet]] · original [[Laplace_Transform_Table_ODEs.pdf]]

## Laplace transforms
$$\mathcal{L}\{f(t)\}=F(s)=\int_0^\infty f(t)e^{-st}\,dt$$
Initial conditions:
$$\mathcal{L}\left\{\frac{dy}{dt}\right\}=sY(s)-y(0),\qquad \mathcal{L}\left\{\frac{d^2y}{dt^2}\right\}=s^2Y(s)-sy(0)-y'(0)$$

| Causal function $f(t)$ | Laplace transform $F(s)$ |
|---|---|
| $u(t)$ | $\dfrac1s$ |
| $t^n u(t)$ | $\dfrac{n!}{s^{n+1}}$ |
| $e^{-at}u(t)$ | $\dfrac{1}{s+a}$ |
| $\sin at\cdot u(t)$ | $\dfrac{a}{s^2+a^2}$ |
| $\cos at\cdot u(t)$ | $\dfrac{s}{s^2+a^2}$ |
| $e^{-at}\sin bt\cdot u(t)$ | $\dfrac{b}{(s+a)^2+b^2}$ |
| $e^{-at}\cos bt\cdot u(t)$ | $\dfrac{s+a}{(s+a)^2+b^2}$ |

## Particular integrals $y_p(x)$
| Term on RHS of ODE | Form of particular integral |
|---|---|
| constant $c$ | constant $k$ |
| linear $ax+b$ | $Ax+B$ |
| polynomial degree $r$: $ax^r+\dots+bx+c$ | $Ax^r+\dots+Bx+k$ |
| $a\cos kx$ | $A\cos kx+B\sin kx$ |
| $a\sin kx$ | $A\cos kx+B\sin kx$ |
| $ae^{kx}$ | $Ae^{kx}$ |
| $ae^{-kx}$ | $Ae^{-kx}$ |
| **Special case**: RHS is $e^{kx}$ and $e^{kx}$ is part of the complementary function | $Axe^{kx}$ |

See [[Laplace Transform]], [[Particular Integrals]].
