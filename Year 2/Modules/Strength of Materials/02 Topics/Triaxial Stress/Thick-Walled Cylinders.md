---
tags: [som, triaxial, pressure-vessels, not-examined]
week: 10
aliases: [Lamé equations, Thick cylinder]
---
# Thick-walled cylinders

Part of [[Triaxial Stress MOC]] · [[SoM Week 10 - Triaxial Stress]] · L30 · **not examined**

> [!key] Lamé's solution
> $$\sigma_r=A-\frac B{r^2},\qquad\sigma_\theta=A+\frac B{r^2}$$
> Find $A,B$ from the pressures at $R_1$ (inside) and $R_2$ (outside), with $\sigma_r=-p$ at a pressurised surface.

Internal pressure only:
$$A=\frac{pR_1^2}{R_2^2-R_1^2},\qquad B=\frac{pR_1^2R_2^2}{R_2^2-R_1^2},\qquad\sigma_{\theta,max}=p\,\frac{R_1^2+R_2^2}{R_2^2-R_1^2}\ \text{at the bore}$$

| End condition | $\sigma_z$ |
|---|---|
| Closed ends | $A$ |
| Moving piston | 0 |
| Between rigid supports | $\nu(\sigma_r+\sigma_\theta)=2\nu A$ |

> [!example] Hydraulic jack
> $p=44$ MPa, $R_1=60$ mm, $\sigma_{\theta,max}=80$ MPa.
> $R_2=60\sqrt{\dfrac{80+44}{80-44}}=111.4$ mm, so $t=\boxed{51.4\text{ mm}}$. The thin-wall formula would give only 33 mm, which is unsafe.

Making the wall thicker has less and less effect: $\sigma_{\theta,max}$ never falls below $p$. **Shrink fits** put the inner cylinder into compression first, which offsets the hoop tension at the bore.

Related: [[Thin-Walled Pressure Vessels]], [[Rotating Discs]]
