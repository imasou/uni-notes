---
tags: [fluids, similarity, method, exam]
week: 6
aliases: [Reynolds number, Similarity, Wind tunnel model]
---
# Dynamic similarity

Part of [[Governing Equations MOC]] · [[Fluids Week 06 - Similarity and Mass Conservation]] · L12

| Type | Same between model and full size |
|---|---|
| Geometric | shape: all lengths in one fixed ratio |
| Kinematic | velocity patterns: streamlines have the same shape |
| Dynamic | force ratios: all relevant dimensionless groups equal |

> [!key] Groups to match
> $$Re=\frac{\rho UL}{\mu}=\frac{\text{inertia force}}{\text{viscous force}},\qquad M=\frac Ua=\frac{U}{\sqrt{\gamma RT}}$$
> Incompressible flow: match $Re$. Compressible flow: match $Re$ **and** $M$.

$C_L$, $C_D$ and $C_p$ then have the same values on the model and at full scale.

## Recipe
1. Full scale: find $\rho,\mu,a$ from the real conditions.
2. Write $Re_m=Re_{fs}$ (and $M_m=M_{fs}$ if compressible).
3. Solve for the unknown tunnel condition.
4. Sense check: a smaller model needs a higher speed, a higher density or a lower viscosity.

## Example 1: car tested in water
A 1:8 model represents a car at 55 mph (24.6 m/s) in air, $\nu_{air}=1.5\times10^{-5}$ m²/s. The model runs in water, $\nu_w=10^{-6}$ m²/s.
$$U_m=U_{fs}\,\frac{L_{fs}}{L_m}\,\frac{\nu_w}{\nu_{air}}=24.6\times8\times\frac{10^{-6}}{1.5\times10^{-5}}=\boxed{13.1\text{ m/s}}$$
In air the model would need $8\times24.6=197$ m/s, where the flow is no longer incompressible.

## Example 2: aircraft model, matching $Re$ and $M$
A one-third scale model is tested in atmospheric-pressure air. The aircraft flies at $M=0.6$ at 7 km. Find the tunnel temperature and speed.

Assume viscosity does not change with temperature and the tunnel runs at $p_m=101\,325$ Pa.

- Aircraft at 7 km: $T_{fs}=242.65$ K, $p_{fs}=0.405\,p_{SL}=4.10\times10^4$ Pa, $U_{fs}=0.6\sqrt{1.4\times287\times242.65}=187.3$ m/s
- Same $M$: $\dfrac{U_m}{U_{fs}}=\sqrt{\dfrac{T_m}{T_{fs}}}$
- Same $Re$ with $\rho=p/RT$: $\dfrac{3p_{fs}U_{fs}}{T_{fs}}=\dfrac{p_mU_m}{T_m}$
- Combine: $T_m=T_{fs}\left(\dfrac{p_m}{3p_{fs}}\right)^2=242.65\left(\dfrac{101\,325}{3\times41\,016}\right)^2=\boxed{164.5\text{ K}}$
- $U_m=187.3\sqrt{164.5/242.65}=\boxed{154\text{ m/s}}$

> [!warning] Common slip
> Use $T_{fs}$ for the aircraft's speed and $T_m$ only for the model. The printed lecture notes put $T_m$ into the aircraft's speed of sound, so their 154 and 127 m/s for aircraft and model should read 187 and 154 m/s.

Related: [[Dimensional Analysis]], [[Fluid Properties]], [[Standard Atmosphere and Altimetry]]
