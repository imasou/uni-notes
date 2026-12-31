---
tags: [som, plane-stress, method, exam]
week: 3
aliases: [Biaxial stress, Pure shear]
---
# Hooke's law for plane stress

Part of [[Plane Stress and Strain MOC]] · [[SoM Week 03 - Strain Gauges and Axial Bars]] · L6

> [!key] Strain from stress
> $$\varepsilon_x=\frac{\sigma_x-\nu\sigma_y}E,\quad\varepsilon_y=\frac{\sigma_y-\nu\sigma_x}E,\quad\varepsilon_z=-\frac\nu E(\sigma_x+\sigma_y),\quad\gamma_{xy}=\frac{\tau_{xy}}G$$
> **Stress from strain**
> $$\sigma_x=\frac E{1-\nu^2}(\varepsilon_x+\nu\varepsilon_y),\quad\sigma_y=\frac E{1-\nu^2}(\varepsilon_y+\nu\varepsilon_x),\quad\tau_{xy}=G\gamma_{xy}$$

**Derivation:** apply each stress alone, include Poisson contraction, and add (superposition).

> [!warning]
> Plane stress still has a strain $\varepsilon_z\ne0$: the plate gets thinner. A negative strain does not always mean compression.

## Pure shear links $E$ and $G$
Pure shear $\tau$ is the same as $\sigma_1=\tau$, $\sigma_2=-\tau$ at 45°. Then $\varepsilon_1=\dfrac{\tau(1+\nu)}E$ and also $\varepsilon_1=\dfrac\gamma2=\dfrac\tau{2G}$, so $G=\dfrac E{2(1+\nu)}$.

## Worked example: steel plate
A plate 400 × 550 × 20 mm has $\sigma_x=67$, $\sigma_y=-23$ MPa, $E=200$ GPa, $\nu=0.3$.

- Max in-plane shear: $\tau_{max}=\frac{67+23}2=45$ MPa. $G=76.9$ GPa, so $\gamma_{max}=\boxed{0.585\times10^{-3}}$
- Thickness: $\varepsilon_z=-\frac{0.3}{200\,000}(44)=-66\times10^{-6}$, so $\Delta t=\boxed{-1.32\ \mu\text{m}}$
- Volume: $\dfrac{\Delta V}V=\varepsilon_x+\varepsilon_y+\varepsilon_z=\dfrac{1-2\nu}E(\sigma_x+\sigma_y)=88\times10^{-6}$, so $\Delta V=\boxed{387\text{ mm}^3}$

Related: [[Strain Transformation]], [[Generalised Hooke's Law]]
