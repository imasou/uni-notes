---
tags: [fluids, statics, method, exam]
week: 1
aliases: [Hydrostatic equilibrium, Pressure variation with depth]
---
# Hydrostatic pressure

Part of [[Fluid Statics MOC]] · [[Fluids Week 01 - Properties and Statics]] · L3

> [!key] Two facts about a fluid at rest
> 1. The pressure at a point is the same in every direction.
> 2. Pressure changes only with height:
> $$\frac{dp}{dz}=-\rho g\quad(z\text{ upwards})$$

For constant $\rho$ this integrates to
$$\boxed{p+\rho gz=\text{constant}}\qquad p_1+\rho gz_1=p_2+\rho gz_2 .$$

If $\rho$ varies (the atmosphere), integrate $dp/dz=-\rho g$ together with $p=\rho RT$: see [[Standard Atmosphere and Altimetry]].

## Where it comes from
- **Same in all directions:** balance forces on a small prism of fluid. Its weight vanishes faster than the face forces as it shrinks, leaving $p_1=p_2=p_3$.
- **Variation with height:** for a small inclined column, $p\,\delta A-(p+\delta p)\,\delta A-\rho g\,\delta A\,\delta L\sin\theta=0$ and $\delta L\sin\theta=\delta z$, so $\delta p=-\rho g\,\delta z$. Only the vertical height matters, not the shape of the container.

## Worked example: inclined tube
A 3.6 m tube at 30° to the horizontal has 1.0 bar at the top and 1.2 bar at the bottom. Find the fluid density.

Height difference $=3.6\sin30°=1.8$ m, so
$$\rho=\frac{\Delta p}{g\,\Delta z}=\frac{0.2\times10^5}{9.81\times1.8}=\boxed{1133\text{ kg/m}^3}$$
The tube diameter is not needed.

> [!tip] Hydraulic lever
> Two pistons at the same level in the same liquid feel the same pressure, so $F_2/F_1=A_2/A_1$. A small force on a small piston holds up a large force on a large one.

Related: [[Manometers]], [[Forces on Submerged Surfaces]], [[Bernoulli's Equation]] (the same equation with $\tfrac12\rho U^2$ added)
