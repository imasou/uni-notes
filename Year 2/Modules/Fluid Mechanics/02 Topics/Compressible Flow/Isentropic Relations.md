---
tags: [fluids, compressible, method, exam]
week: 11
aliases: [Stagnation temperature, Total temperature, Stagnation properties]
---
# Isentropic relations

Part of [[Compressible Flow MOC]] · [[Fluids Week 11 - Isentropic Flow and Nozzles]] · L22

**Stagnation (total) values**, with subscript 0, are what the gas would have if brought to rest without losses or heat transfer.

> [!key] Stagnation to static
> $$\frac{T_0}T=1+\frac{\gamma-1}2M^2,\qquad\frac{p_0}p=\left(1+\frac{\gamma-1}2M^2\right)^{\frac\gamma{\gamma-1}},\qquad\frac{\rho_0}\rho=\left(1+\frac{\gamma-1}2M^2\right)^{\frac1{\gamma-1}}$$
> For air the exponents are 3.5 and 2.5, and $\frac{\gamma-1}2=0.2$.

**Derivation:** put $V_0=0$ in the compressible Bernoulli equation, divide by $p/\rho$, use $a^2=\gamma p/\rho$, and eliminate the density ratio with $p/\rho^\gamma=$ constant.

## Recipe
1. Find the **static** temperature. If only $T_0$ and $V$ are known: $T=T_0-\dfrac{V^2}{2c_p}$, with $c_p=\dfrac{\gamma R}{\gamma-1}=1004.5$ J/(kg K).
2. $a=\sqrt{\gamma RT}$, then $M$.
3. Use the ratios. For mass flow: $\rho=p/RT$ and $\dot m=\rho AV$, all static values.

## Worked example
Air has stagnation temperature 60 °C, stagnation pressure 3 bar and velocity 450 m/s. Find the Mach number and static pressure.

- $T=333.15-\dfrac{450^2}{2\times1004.5}=232.4$ K
- $a=\sqrt{1.4\times287\times232.4}=305.5$ m/s, so $M=\boxed{1.47}$
- $p=\dfrac{3}{(1+0.2\times1.47^2)^{3.5}}=\boxed{0.85\text{ bar}}$

> [!warning] Static temperature in $a$
> The handwritten solution puts $T_0$ into $\sqrt{\gamma RT}$ and gets $M=1.23$, $p=1.19$ bar. The speed of sound depends on the **static** temperature, so the values above are the consistent ones.

Small-$M$ check: expanding $p_0/p$ gives $p_0\approx p+\tfrac12\rho V^2$, the incompressible result ✓.

Related: [[Speed of Sound and Mach Cone]], [[Nozzles and Choked Flow]]
