---
tags: [som, axial, exam]
week: 4
aliases: [Inclined section]
---
# Stresses on inclined sections

Part of [[Tension and Compression MOC]] · [[SoM Week 04 - Indeterminate Bars and Impact]] · L8

> [!key] Bar with axial stress $\sigma_x$, section inclined at $\phi$ to the cross-section
> $$\sigma_\phi=\sigma_x\cos^2\phi=\frac{\sigma_x}2(1+\cos2\phi),\qquad\lvert\tau_\phi\rvert=\frac{\sigma_x}2\sin2\phi$$

| $\phi$ | $\sigma_\phi$ | $\lvert\tau_\phi\rvert$ | Meaning |
|---|---|---|---|
| 0° | $\sigma_x$ | 0 | largest normal stress |
| 45° | $\sigma_x/2$ | $\sigma_x/2$ | **largest shear stress** |
| 90° | 0 | 0 | no stress on longitudinal planes |

This is [[Stress Transformation]] with $\sigma_y=\tau_{xy}=0$.

**Why it matters:** a ductile bar yields by shear on planes at 45°, and a brittle bar in tension breaks straight across. A material weak in shear can fail at 45° even under pure tension.

Related: [[Maximum Shear Stress]], [[Torsion Shear Stress]] (the opposite pattern)
