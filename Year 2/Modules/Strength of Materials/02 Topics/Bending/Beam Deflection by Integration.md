---
tags: [som, bending, deflection, method, exam]
week: 7
aliases: [Deflection curve, Direct integration, Beam equation]
---
# Beam deflection by integration

Part of [[Bending MOC]] · [[SoM Week 07 - Bending Stress and Deflection]] · L22

> [!key]
> $$\frac{d^2v}{dx^2}=\frac{M(x)}{EI}\ \longrightarrow\ \text{slope}\ \frac{dv}{dx}\ \longrightarrow\ \text{deflection}\ v$$
> $v$ is positive upwards. $M$ is positive sagging.

It is the exact curvature simplified for small slopes. $EI$ is the flexural rigidity.

| Support | Conditions |
|---|---|
| Pin or roller | $v=0$ |
| Fixed | $v=0$ and $dv/dx=0$ |
| Between regions | $v$ and $dv/dx$ continuous |
| Symmetry at mid-span | $dv/dx=0$ |

## Recipe
1. Reactions, then $M(x)$ in each region.
2. Integrate twice: two constants for each region.
3. Apply the boundary and continuity conditions.
4. Largest deflection: at the free end, or where $dv/dx=0$.

## Worked example: simply supported, uniform load
$M=\dfrac{w\ell}2x-\dfrac w2x^2$
$$EI\frac{dv}{dx}=\frac{w\ell}4x^2-\frac w6x^3+C_1,\qquad EIv=\frac{w\ell}{12}x^3-\frac w{24}x^4+C_1x+C_2$$
$v(0)=0\Rightarrow C_2=0$. $\ v(\ell)=0\Rightarrow C_1=-\dfrac{w\ell^3}{24}$.
$$\boxed{v\left(\tfrac\ell2\right)=-\frac{5w\ell^4}{384EI}},\qquad\text{end slopes}=\mp\frac{w\ell^3}{24EI}$$

> [!example] Bookshelf
> Pine ($E=10$ GPa), 1 m span, 200 × 18 mm, 20 kg of books. $w=0.196$ N/mm and $I=97\,200$ mm⁴ give a sag of $\boxed{2.6\text{ mm}}$. The bending stress is only 2.3 MPa, so stiffness governs, not strength.

## Worked example: cantilever, end load
With $x$ from the wall, $M=-F(\ell-x)$ and $v(0)=v'(0)=0$:
$$v(\ell)=-\frac{F\ell^3}{3EI},\qquad v'(\ell)=-\frac{F\ell^2}{2EI}$$

Related: [[Superposition and Standard Deflections]], [[Castigliano's Theorem]]; Mathematics 2: [[Second-Order Linear ODEs]]
