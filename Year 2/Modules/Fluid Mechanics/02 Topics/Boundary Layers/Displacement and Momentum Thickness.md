---
tags: [fluids, boundary-layers, method, exam]
week: 8
aliases: [Displacement thickness, Momentum thickness, Shape factor]
---
# Displacement and momentum thickness

Part of [[Boundary Layers MOC]] · [[Fluids Week 08 - Boundary Layer Theory]] · L16

> [!key] Definitions
> $$\delta^*=\int_0^\delta\left(1-\frac{\rho u}{\rho_\infty U_\infty}\right)dy,\qquad\theta=\int_0^\delta\frac{\rho u}{\rho_\infty U_\infty}\left(1-\frac{u}{U_\infty}\right)dy,\qquad H=\frac{\delta^*}{\theta}$$

- $\delta^*$: how far the outer streamlines are pushed outwards. It is the missing **mass flow** expressed as a thickness.
- $\theta$: the missing **momentum flow** expressed as a thickness.
- Always $\delta>\delta^*>\theta$.

| State | Shape factor $H$ |
|---|---|
| Laminar | about 2.5 |
| Turbulent | about 1.4 |
| Separated or about to separate | above 3 |

## Recipe
1. Let $\eta=y/\delta$, so $dy=\delta\,d\eta$ and the limits become 0 to 1.
2. Write $f(\eta)=u/U_\infty$ (constant density).
3. $\dfrac{\delta^*}{\delta}=\displaystyle\int_0^1(1-f)\,d\eta$ and $\dfrac\theta\delta=\int_0^1f(1-f)\,d\eta$.

## Worked example: two profiles
**Laminar**, $f=2\eta-\eta^2$:
$$\frac{\delta^*}{\delta}=\int_0^1(1-2\eta+\eta^2)\,d\eta=\boxed{\tfrac13}$$
$$\frac\theta\delta=\int_0^1(2\eta-5\eta^2+4\eta^3-\eta^4)\,d\eta=1-\tfrac53+1-\tfrac15=\boxed{\tfrac2{15}},\qquad H=\boxed{2.5}$$

**Turbulent power law**, $f=\eta^{1/n}$:
$$\frac{\delta^*}{\delta}=1-\frac{n}{n+1}=\boxed{\frac1{n+1}},\qquad\frac\theta\delta=\frac{n}{n+1}-\frac{n}{n+2}=\boxed{\frac{n}{(n+1)(n+2)}},\qquad H=\boxed{\frac{n+2}{n}}$$
For $n=7$, $H=1.29$. The profile is fuller, so $H$ is smaller ✓.

Related: [[Flat Plate Boundary Layer]], [[Flow Separation]]
