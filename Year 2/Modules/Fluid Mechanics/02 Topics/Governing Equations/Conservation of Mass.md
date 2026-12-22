---
tags: [fluids, governing-equations, derivation]
week: 6
aliases: [Continuity (3D), General continuity equation]
---
# Conservation of mass (general form)

Part of [[Governing Equations MOC]] · [[Fluids Week 06 - Similarity and Mass Conservation]] · L13

> [!key] Continuity
> **Integral:** $\displaystyle\iiint\frac{\partial\rho}{\partial t}\,d\vartheta+\iint\rho\mathbf V\cdot d\mathbf S=0$
> **Differential:** $\displaystyle\frac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf V)=0$

In words: the rate mass builds up inside + the net rate mass leaves = 0.

## Integral to differential
Gauss's divergence theorem turns the surface integral into a volume integral, $\iint\mathbf X\cdot d\mathbf S=\iiint\nabla\cdot\mathbf X\,d\vartheta$. The combined integral is zero for **any** volume, so the integrand itself is zero. The two forms are therefore equivalent. The same step is used for momentum and energy.

## Special cases
| Flow | Equation |
|---|---|
| Steady | $\dfrac{\partial(\rho u)}{\partial x}+\dfrac{\partial(\rho v)}{\partial y}+\dfrac{\partial(\rho w)}{\partial z}=0$ |
| Incompressible (steady or not) | $\dfrac{\partial u}{\partial x}+\dfrac{\partial v}{\partial y}+\dfrac{\partial w}{\partial z}=0$ |
| 2D incompressible | $\dfrac{\partial u}{\partial x}+\dfrac{\partial v}{\partial y}=0$ |
| 1D steady duct | $\rho AU=$ constant |

Related: [[Continuity Equation]], [[Navier-Stokes Equations]]; the divergence operator comes from vector calculus.
