---
tags: [fluids, boundary-layers, derivation, exam]
week: 8
aliases: [Order of magnitude analysis, Prandtl boundary layer equations]
---
# Boundary layer equations

Part of [[Boundary Layers MOC]] · [[Fluids Week 08 - Boundary Layer Theory]] · L17

> [!key] 2D, steady, incompressible
> $$\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0,\qquad u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}=-\frac1\rho\frac{\partial p}{\partial x}+\nu\frac{\partial^2u}{\partial y^2},\qquad\frac{\partial p}{\partial y}=0$$

The last one says pressure does not change **across** the layer. The wall feels the pressure of the outer flow, which can be found from inviscid theory.

## Order-of-magnitude analysis
Two length scales are needed because the layer is thin: $x\sim L$, $y\sim\delta$, with $\delta\ll L$, and $u\sim U_\infty$.

1. **Continuity:** $\dfrac{U_\infty}{L}\sim\dfrac v\delta$, so $v\sim\dfrac{U_\infty\delta}{L}$, which is small.
2. **Convective terms:** both are of order $\dfrac{U_\infty^2}{L}$.
3. **Viscous terms:** $\nu\dfrac{U_\infty}{L^2}$ and $\nu\dfrac{U_\infty}{\delta^2}$. The first is much smaller, so drop $\partial^2u/\partial x^2$.
4. **Viscous and convective terms must balance** inside the layer:
$$\nu\frac{U_\infty}{\delta^2}\sim\frac{U_\infty^2}{L}\quad\Rightarrow\quad\boxed{\frac\delta L\sim\frac1{\sqrt{Re_L}}}$$

A higher Reynolds number gives a thinner layer. The exact flat plate solution only adds a constant: $\delta=5x/\sqrt{Re_x}$.

Related: [[Navier-Stokes Equations]], [[Flat Plate Boundary Layer]]
