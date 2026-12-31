---
tags: [som, axial, pressure-vessels, method, exam]
week: 5
aliases: [Hoop stress, Longitudinal stress, Thin-walled cylinder, Thin-walled sphere]
---
# Thin-walled pressure vessels

Part of [[Tension and Compression MOC]] · [[SoM Week 05 - Limit Load, Vessels and Torsion]] · L13

> [!key] Internal pressure $p$, inner radius $R_i$, thickness $t$ (thin: $t\lesssim R_i/10$)
> | | $\sigma_1$ (hoop) | $\sigma_2$ (longitudinal) |
> |---|---|---|
> | Closed cylinder | $\dfrac{pR_i}t$ | $\dfrac{pR_i}{2t}$ |
> | Sphere | $\dfrac{pR_i}{2t}$ | $\dfrac{pR_i}{2t}$ |

**Where they come from:** cut the vessel and balance pressure × projected area against stress × wall area.
- Along the axis: $p(2R_i)L=2\sigma_1tL$
- Across the axis: $p\pi R_i^2=\sigma_2(2\pi R_it)$

The hoop stress is double the longitudinal one, so pipes and sausages split **lengthwise**. For the same radius and pressure a sphere needs half the wall thickness of a cylinder.

The radial stress (between $-p$ and 0) is ignored, so the wall is in biaxial plane stress:
$$\varepsilon_1=\frac{\sigma_1-\nu\sigma_2}E,\qquad\varepsilon_2=\frac{\sigma_2-\nu\sigma_1}E,\qquad\Delta R_i=\varepsilon_1R_i$$

> [!example] Steel cylinder
> $R_i=500$, $t=10$ mm, $p=2$ MPa, $E=200$ GPa, $\nu=0.3$: $\sigma_1=\boxed{100}$, $\sigma_2=\boxed{50\text{ MPa}}$.
> $\varepsilon_1=425\times10^{-6}$, $\varepsilon_2=100\times10^{-6}$, so $\Delta R=\boxed{0.21\text{ mm}}$.

> [!example] Bolted sphere
> $D_i=300$, $t=5$ mm, $\sigma_{allow}=300$ MPa: $p_{max}=\dfrac{2t\sigma}{R_i}=\boxed{20\text{ MPa}}$.
> The two halves are held by 20 bolts of 14 mm. Force $=p\pi R_i^2=1414$ kN, or 70.7 kN per bolt, so the bolt stress is $\boxed{459\text{ MPa}}$. The bolts need stronger steel than the shell.

Thick walls: [[Thick-Walled Cylinders]] (not examined).

Related: [[Hooke's Law for Plane Stress]], [[Maximum Shear Stress]]
