---
tags: [som, fundamentals, definitions]
week: 1
aliases: [Normal stress, Shear stress, Complementary shear stress]
---
# Stress

Part of [[SoM Fundamentals MOC]] · [[SoM Week 01 - Forces and Stress]] · L2

> [!key] Force per unit area at a point
> $$\sigma=\lim_{\Delta A\to0}\frac{\Delta F_n}{\Delta A}\ \text{(normal)},\qquad\tau=\lim_{\Delta A\to0}\frac{\Delta F_t}{\Delta A}\ \text{(shear)}$$
> For a uniform axial force: $\sigma=\dfrac NA$. Unit: MPa = N/mm².

- $\sigma>0$ is tension and $\sigma<0$ is compression.
- $\tau_{xy}$: the first subscript is the **face** (its normal), the second is the **direction**.
- $\tau_{xy}>0$ acts in $+y$ on the face pointing in $+x$ (up on the right-hand face).

## Complementary shear stresses
Moment equilibrium of a tiny element gives
$$\boxed{\tau_{xy}=\tau_{yx}}$$
Shear never acts on one pair of faces alone. The arrows on two adjacent faces either both point to their shared corner or both point away from it.

In 3D there are 9 stress components, but only 6 are independent: $\sigma_x,\sigma_y,\sigma_z,\tau_{xy},\tau_{yz},\tau_{zx}$.

> [!warning] Stresses are not forces
> You cannot add stresses acting on different areas. Multiply each by its own area, then add the forces.

Related: [[Stress Transformation]], [[Direct Shear]]
