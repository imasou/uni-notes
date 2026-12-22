---
tags: [fluids, measurement, method, exam]
week: 5
aliases: [Pitot tube]
---
# Pitot-static tube

Part of [[Inviscid Flow MOC]] · [[Fluids Week 05 - Lift and Flow Measurement]] · L11

> [!key] Velocity from two pressures
> $$p_{total}-p=\tfrac12\rho U^2\quad\Rightarrow\quad\boxed{U=\sqrt{\frac{2(p_{total}-p)}{\rho}}=\sqrt{\frac{2\rho_mg\,\Delta h}{\rho}}}$$
> $\rho$ is the **flowing** fluid and $\rho_m$ is the manometer liquid.

- The front hole faces the flow. Fluid stops there, so it reads total (stagnation) pressure.
- The side holes lie parallel to the flow and read static pressure.
- A single probe carries both, and a manometer across it gives the dynamic pressure directly.

> [!example] Wind tunnel
> 10 mm of water, air density 1.2 kg/m³: $U=\sqrt{\dfrac{2\times1000\times9.81\times0.010}{1.2}}=\boxed{12.8\text{ m/s}}$.
> With a 0.5 m chord and $\mu=1.8\times10^{-5}$, $Re=\dfrac{1.2\times12.79\times0.5}{1.8\times10^{-5}}=4.26\times10^5$.

> [!warning]
> This uses incompressible Bernoulli, so keep it to $M<0.3$. At higher speed use [[Isentropic Relations]].

Related: [[Manometers]], [[Venturi and Orifice Meters]]
