---
tags: [som, plane-stress, method, exam]
week: 2
aliases: [Maximum in-plane shear stress]
---
# Maximum shear stress

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 02 - Strain and Principal Stresses]] · L5

> [!key] In-plane maximum
> $$\tau_{max,min}=\pm\sqrt{\left(\frac{\sigma_x-\sigma_y}2\right)^2+\tau_{xy}^2}=\pm\frac{\sigma_1-\sigma_2}2,\qquad\phi_s=\phi_p\pm45°$$

On these planes the normal stress is **not** zero. It equals the mean, $\frac12(\sigma_x+\sigma_y)$.

For the wall in [[Principal Stresses]]: $\tau_{max}=\frac{1-(-9)}2=5$ MPa on planes with $\phi_s=26.6°$ and $-63.4°$, with a normal stress of $-4$ MPa.

## Worked example: allowable range
On a strut $\sigma_x=43$ and $\tau_{xy}=10$ MPa. The shear stress is limited to 15 MPa. Find the allowable $\sigma_y$.
$$\left(\frac{43-\sigma_y}2\right)^2+10^2\le15^2\quad\Rightarrow\quad\lvert43-\sigma_y\rvert\le2\sqrt{125}=22.4$$
$$\boxed{20.6\le\sigma_y\le65.4\text{ MPa}}$$
The two roots are the ends of a range, not two alternative answers.

> [!info] Out-of-plane shear
> With $\sigma_3=0$, the largest shear at the point is $\frac12(\sigma_{max}-\sigma_{min})$ over all **three** principal stresses. If $\sigma_1$ and $\sigma_2$ have the same sign, that is bigger than the in-plane value.

Related: [[Principal Stresses]], [[Thin-Walled Pressure Vessels]]
