---
tags: [fluids, boundary-layers, definitions, exam]
week: 8
aliases: [Skin friction coefficient, Wall shear stress, Form drag]
---
# Boundary layer basics

Part of [[Boundary Layers MOC]] · [[Fluids Week 08 - Boundary Layer Theory]] · L16

> [!key] The idea
> Fluid touching a wall does not move (no slip). The **boundary layer** is the thin region where the speed rises from zero at the wall to the free-stream value. Viscosity matters inside it and can be neglected outside.

It explains drag, which inviscid theory predicts as zero ([[Flow over a Cylinder]]):

| Drag | Comes from | Dominates for |
|---|---|---|
| Skin friction | wall shear stress | slender, streamlined bodies |
| Form (pressure) | low pressure in the separated wake | blunt bodies |

## Definitions
$$\tau_w=\mu\left.\frac{du}{dy}\right|_{y=0},\qquad c_f=\frac{\tau_w}{\tfrac12\rho_\infty U_\infty^2}$$

The **boundary layer thickness** $\delta$ is the distance from the wall where $u=0.99U_\infty$. It grows along the surface. The edge is hard to measure, so the integral thicknesses in [[Displacement and Momentum Thickness]] are used instead.

Related: [[Flat Plate Boundary Layer]], [[Flow Separation]]
