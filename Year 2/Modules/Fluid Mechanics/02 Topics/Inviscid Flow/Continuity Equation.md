---
tags: [fluids, inviscid, method, exam]
week: 2
aliases: [Mass conservation, Bulk velocity]
---
# Continuity equation

Part of [[Inviscid Flow MOC]] · [[Fluids Week 02 - Atmosphere and Bernoulli]] · L5

> [!key] Mass is conserved
> **1D (pipes, ducts):** $\dot m=\rho AU=$ constant
> **2D incompressible:** $\dfrac{\partial u}{\partial x}+\dfrac{\partial v}{\partial y}=0$, that is $\nabla\cdot\mathbf V=0$

For constant density, $A_1U_1=A_2U_2$: halve the diameter and the speed goes up by four.

If the velocity varies over the section, use the bulk (average) velocity:
$$\bar U=\frac{\dot m}{\rho A}=\frac1{\rho A}\int_A\rho U\,dA$$

## 2D form from a small control volume
Mass enters the left face as $\rho u\,dy$ and leaves the right face as $\rho\left(u+\frac{\partial u}{\partial x}dx\right)dy$. The net inflow in $x$ is $-\rho\frac{\partial u}{\partial x}dx\,dy$, and similarly for $y$. In steady flow the total is zero.

> [!example] Is $u=2x,\ v=-2y$ a possible incompressible flow?
> $\partial u/\partial x+\partial v/\partial y=2-2=0$ ✓. Yes.

Full 3D, unsteady version: [[Conservation of Mass]].

Related: [[Bernoulli's Equation]], [[Stream Function]] (satisfies continuity automatically)
