---
tags: [som, plane-stress, method, exam]
week: 2
aliases: [Principal directions, Principal stress]
---
# Principal stresses

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 02 - Strain and Principal Stresses]] · L5

> [!key] Largest and smallest normal stress at a point
> $$\sigma_{1,2}=\frac{\sigma_x+\sigma_y}2\pm\sqrt{\left(\frac{\sigma_x-\sigma_y}2\right)^2+\tau_{xy}^2},\qquad\tan2\phi_p=\frac{2\tau_{xy}}{\sigma_x-\sigma_y}$$
> The two principal directions are 90° apart. **Shear stress is zero** on principal planes.

## Which stress goes with which angle?
- If $\sigma_x>\sigma_y$, the calculator value of $\phi_p$ is the direction of $\sigma_1$.
- If $\sigma_x<\sigma_y$, it is the direction of $\sigma_2$, so add 90° for $\sigma_1$.
- Always safe: put $\phi_p$ back into the equation for $\sigma_n$.

## Worked example: concrete wall
$\sigma_x=0$, $\sigma_y=-8$, $\tau_{xy}=-3$ MPa.
$$\sigma_{1,2}=-4\pm\sqrt{4^2+3^2}=-4\pm5\quad\Rightarrow\quad\boxed{\sigma_1=1,\ \sigma_2=-9\text{ MPa}}$$
$$\tan2\phi_p=\frac{-6}8\Rightarrow\phi_p=\boxed{-18.4°}\ \text{for }\sigma_1$$
The wall has a small tensile stress even though it is only pushed. That matters because concrete is weak in tension.

> [!example] Is a rotor safe?
> $\sigma_x=80$, $\sigma_y=20$, $\tau_{xy}=40$ MPa, allowable 90 MPa. $\sigma_{1,2}=50\pm50=100,\ 0$ MPa at 26.6°. Both given stresses are below 90, but $\sigma_1=100>90$, so it is **not safe**.

Quick check: $\sigma_1+\sigma_2=\sigma_x+\sigma_y$.

Related: [[Maximum Shear Stress]], [[Stress Transformation]]
