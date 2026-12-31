---
tags: [som, plane-stress, method, exam]
week: 2
aliases: [Stresses on an inclined plane, Plane stress]
---
# Stress transformation

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 02 - Strain and Principal Stresses]] · L4

**Plane stress:** all stresses act in the $xy$ plane, so $\sigma_z=\tau_{xz}=\tau_{yz}=0$. This holds in thin plates and on any free surface.

> [!key] Plane whose normal is at $\phi$ to $x$ (anticlockwise)
> $$\sigma_n=\tfrac12(\sigma_x+\sigma_y)+\tfrac12(\sigma_x-\sigma_y)\cos2\phi+\tau_{xy}\sin2\phi$$
> $$\sigma_{n'}=\tfrac12(\sigma_x+\sigma_y)-\tfrac12(\sigma_x-\sigma_y)\cos2\phi-\tau_{xy}\sin2\phi$$
> $$\tau_n=-\tfrac12(\sigma_x-\sigma_y)\sin2\phi+\tau_{xy}\cos2\phi$$

They come from force equilibrium of a small wedge. Multiply each stress by its own face area first.

## Recipe
1. Write $\sigma_x,\sigma_y,\tau_{xy}$ **with signs**.
2. Find $\phi$: the angle to the **normal**, not to the plane. Clockwise is negative.
3. Substitute.
4. Check $\sigma_n+\sigma_{n'}=\sigma_x+\sigma_y$.

## Worked example
$\sigma_x=-46$, $\sigma_y=12$, $\tau_{xy}=-19$ MPa. Rotate the element 15° clockwise ($\phi=-15°$).

- Mean $=-17$, half-difference $=-29$, $\cos(-30°)=0.866$, $\sin(-30°)=-0.5$
- $\sigma_{x'}=-17-29(0.866)-19(-0.5)=\boxed{-32.6\text{ MPa}}$
- $\sigma_{y'}=-17+29(0.866)+19(-0.5)=\boxed{-1.4\text{ MPa}}$
- $\tau_{x'y'}=29(-0.5)-19(0.866)=\boxed{-31.0\text{ MPa}}$
- Check: $-32.6-1.4=-34=-46+12$ ✓

> [!example] Inclined weld
> A bar in tension at 100 MPa has a weld whose normal is at 25° to the axis. $\sigma_n=50+50\cos50°=82.1$ MPa and $\tau_n=-50\sin50°=-38.3$ MPa.

Related: [[Principal Stresses]], [[Stresses on Inclined Sections]]
