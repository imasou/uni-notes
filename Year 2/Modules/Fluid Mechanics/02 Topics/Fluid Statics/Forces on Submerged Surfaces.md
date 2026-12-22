---
tags: [fluids, statics, method, exam]
week: 1
aliases: [Buoyancy, Centre of pressure, Archimedes]
---
# Forces on submerged surfaces

Part of [[Fluid Statics MOC]] · [[Fluids Week 01 - Properties and Statics]] · L3–L4

> [!key] Key point
> Pressure acts normal to a surface, so $F=\int p\,dA$ is normal to it too. For a flat surface in one liquid, $F=(\text{pressure at the centroid})\times A$.

## Recipe
1. Choose gauge or absolute pressure. Use gauge if the atmosphere also acts on the other side.
2. Write $p$ at the top and bottom of each fluid layer.
3. **Flat wall:** the force per metre width is the area of the pressure diagram.
4. **Inclined or curved surface:** split it into components.
   - $R_H$ = force on the vertical projection of the surface.
   - $R_V$ = weight of fluid above the surface (plus $p_{atm}\times$ horizontal area when using absolute pressure).
   - $R=\sqrt{R_H^2+R_V^2}$ at $\theta=\tan^{-1}(R_V/R_H)$ to the horizontal.

The resultant acts through the **centre of pressure**. On a horizontal plate that is the centroid. On a vertical wall with zero pressure at the top edge it is two-thirds of the way down.

## Worked example: inclined plate
A thin plate 3 m long slopes at 30° against the wall of an open water tank. Its bottom edge is 3 m deep, so its top edge is at $3-3\sin30°=1.5$ m. Find the normal force per metre width, with $p_{atm}=101\,325$ Pa.

- $R_V=\rho g\cdot\tfrac12(3+1.5)(3\cos30°)+p_{atm}(3\cos30°)=0.573\times10^5+2.633\times10^5=3.206\times10^5$ N/m
- $R_H=\tfrac12\big[(p_{atm}+1.5\rho g)+(p_{atm}+3\rho g)\big]\times1.5=1.851\times10^5$ N/m
- $R=\sqrt{R_V^2+R_H^2}=\boxed{3.70\times10^5\text{ N/m}}$

Check with the centroid: mean depth 2.25 m gives $(101\,325+22\,073)\times3=3.70\times10^5$ ✓.

## Buoyancy (Archimedes)
- An immersed body feels an upward force equal to the weight of fluid it displaces.
- A floating body displaces its own weight of fluid.

Practice: gate and tank-wall problems in [[Fluids Tutorials - Worked Solutions]] (Tutorial 1).

Related: [[Hydrostatic Pressure]]
