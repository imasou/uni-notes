---
tags: [som, plane-strain, measurement, method, exam]
week: 3
aliases: [Strain gauge, Rosette]
---
# Strain rosettes

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 03 - Strain Gauges and Axial Bars]] · L7

A strain gauge measures only the **normal** strain along its own direction. Three gauges give three equations for $\varepsilon_x,\varepsilon_y,\gamma_{xy}$:
$$\varepsilon_i=\varepsilon_x\cos^2\phi_i+\varepsilon_y\sin^2\phi_i+\gamma_{xy}\sin\phi_i\cos\phi_i$$

> [!key] Standard layouts
> **45° (rectangular), gauges at 0°, 45°, 90°:**
> $$\varepsilon_x=\varepsilon_a,\quad\varepsilon_y=\varepsilon_c,\quad\gamma_{xy}=2\varepsilon_b-(\varepsilon_a+\varepsilon_c)$$
> **60° (delta), gauges at 0°, 60°, 120°:**
> $$\varepsilon_x=\varepsilon_a,\quad\varepsilon_y=\tfrac13(2\varepsilon_b+2\varepsilon_c-\varepsilon_a),\quad\gamma_{xy}=\tfrac2{\sqrt3}(\varepsilon_b-\varepsilon_c)$$

## From gauges to stresses
readings → $\varepsilon_x,\varepsilon_y,\gamma_{xy}$ → $\varepsilon_{1,2}$ → Hooke's law → $\sigma_{1,2}$

## Worked example
45° rosette on steel ($E=200$ GPa, $\nu=0.3$): $\varepsilon_a=520$, $\varepsilon_b=360$, $\varepsilon_c=-80$ (all $\times10^{-6}$).

1. $\varepsilon_x=520$, $\varepsilon_y=-80$, $\gamma_{xy}=720-440=280$
2. $\varepsilon_{1,2}=220\pm\sqrt{300^2+140^2}=\boxed{551,\ -111}$ at $\phi_p=\boxed{12.5°}$
3. $\gamma_{max}=551+111=\boxed{662}$
4. $\sigma_1=\dfrac{200\,000}{0.91}(551.1-0.3\times111.1)\times10^{-6}=\boxed{113.8\text{ MPa}}$ and $\sigma_2=\boxed{11.9\text{ MPa}}$

$\sigma_2$ is tensile although $\varepsilon_2$ is negative. That is the Poisson effect.

Related: [[Strain Transformation]], [[Hooke's Law for Plane Stress]]
