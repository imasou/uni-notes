---
tags: [som, plane-strain, method, exam]
week: 3
aliases: [Principal strains, Plane strain, Maximum shear strain]
---
# Strain transformation

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 03 - Strain Gauges and Axial Bars]] · L7

> [!key] Same equations, with $\gamma/2$
> $$\varepsilon_n=\tfrac12(\varepsilon_x+\varepsilon_y)+\tfrac12(\varepsilon_x-\varepsilon_y)\cos2\phi+\frac{\gamma_{xy}}2\sin2\phi$$
> $$\varepsilon_{1,2}=\frac{\varepsilon_x+\varepsilon_y}2\pm\sqrt{\left(\frac{\varepsilon_x-\varepsilon_y}2\right)^2+\left(\frac{\gamma_{xy}}2\right)^2},\qquad\tan2\phi_p=\frac{\gamma_{xy}}{\varepsilon_x-\varepsilon_y}$$
> $$\gamma_{max}=\varepsilon_1-\varepsilon_2$$

**Plane strain** means $\varepsilon_z=\gamma_{xz}=\gamma_{yz}=0$ (long dams, tunnels). The in-plane equations are pure geometry, so they also apply on a free surface in plane **stress**.

For an isotropic material the principal directions of stress and strain are the same.

## Worked example: one gauge on a brass plate
Biaxial stress, $\sigma_x=74$ MPa, $\sigma_y$ unknown, $E=110$ GPa, $\nu=0.34$. A gauge at 35° reads $390\times10^{-6}$.

With no shear, put Hooke's law into the $\varepsilon_n$ equation and multiply by $2E$:
$$\sigma_x[(1-\nu)+(1+\nu)\cos70°]+\sigma_y[(1-\nu)-(1+\nu)\cos70°]=2E\varepsilon_{35}$$
$$74(1.1183)+0.2017\,\sigma_y=85.8\quad\Rightarrow\quad\sigma_y=\boxed{15.1\text{ MPa}}$$
$$\tau_{max}=\frac{74-15.1}2=\boxed{29.5\text{ MPa}},\qquad\gamma_{max}=\frac{\tau_{max}}G=\frac{29.5}{41\,045}=\boxed{0.718\times10^{-3}}$$

> [!warning]
> Forgetting to halve $\gamma_{xy}$ is the most common error here.

Related: [[Strain Rosettes]], [[Stress Transformation]]
