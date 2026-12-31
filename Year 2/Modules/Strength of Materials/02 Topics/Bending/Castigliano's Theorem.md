---
tags: [som, bending, energy, method, exam]
week: 8
aliases: [Strain energy, Castigliano, Fictitious force]
---
# Castigliano's theorem

Part of [[Bending MOC]] · [[SoM Week 08 - Castigliano and Buckling]] · L23

> [!key]
> $$\delta_i=\frac{\partial U}{\partial F_i},\qquad\varphi_i=\frac{\partial U}{\partial M_i}$$
> $\delta_i$ is the deflection at $F_i$, **in the direction of** $F_i$. A negative answer means the opposite direction.
> $$U=\int\frac{M^2}{2EI}dx+\sum\frac{N^2\ell}{2EA}+\int\frac{T^2}{2GI_p}dx$$

Valid for linear elastic structures. Shear energy is normally neglected.

## Recipe
1. No load where you want the deflection? Add a **fictitious** force $F_0$ (or moment $M_0$ for a slope).
2. Write $M(x)$, $N$, $T$ including it.
3. Differentiate **before** integrating: $\delta=\displaystyle\int\frac M{EI}\frac{\partial M}{\partial F_0}dx+\sum\frac{N\ell}{EA}\frac{\partial N}{\partial F_0}$
4. Set $F_0=0$ and then integrate.

## Example 1: cantilever with uniform load
$x$ from the free end: $M=-F_0x-\dfrac{wx^2}2$, $\ \dfrac{\partial M}{\partial F_0}=-x$.
$$\delta=\frac1{EI}\int_0^\ell\frac{wx^3}2dx=\boxed{\frac{w\ell^4}{8EI}}$$

## Example 2: bracket in bending and torsion
Steel rod $d=20$ mm bent in a horizontal L: 300 mm from the wall, then 200 mm at a right angle. 200 N down at the tip, $E=200$, $G=80$ GPa.
$$\delta=\frac{Pb^3}{3EI}+\frac{Pa^3}{3EI}+\frac{Pb^2a}{GI_p}=0.340+1.146+1.910=\boxed{3.40\text{ mm}}$$
Twisting of the first arm gives more than half of it.

## Example 3: truss
For a pin-jointed truss $U=\sum N_i^2\ell_i/2EA$. Make a table with columns $N_i$, $\partial N_i/\partial F$, $\ell_i$ and add the products. For the wall-crane truss in the notes (load $F$ at the tip, equal $EA$, panel length $\ell$) the tip drops $(6+4\sqrt2)\dfrac{F\ell}{EA}\approx11.7\dfrac{F\ell}{EA}$.

> [!warning]
> - Two equal loads both called $F$: give them different names, differentiate with respect to one, then set them equal.
> - Do not set $F_0=0$ before differentiating.

Related: [[Statically Indeterminate Beams]], [[Impact Loading]], [[Statics Review]] (truss forces)
