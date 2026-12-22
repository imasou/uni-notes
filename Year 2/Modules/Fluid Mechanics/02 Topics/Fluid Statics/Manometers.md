---
tags: [fluids, statics, measurement, exam]
week: 2
aliases: [U-tube manometer, Gauge pressure, Absolute pressure]
---
# Manometers

Part of [[Fluid Statics MOC]] · [[Fluids Week 02 - Atmosphere and Bernoulli]] · L4

> [!key] Key point
> $$p_{abs}=p_{ref}+p_{gauge},\qquad p_{gauge}=\rho_m g h$$
> $\rho_m$ is the density of the **manometer liquid** and $h$ is the level difference between the limbs.

## Recipe
1. Pick a horizontal level that passes through the same continuous liquid in both limbs. Pressure is equal there.
2. Write the pressure at that level from each side.
3. Equate and solve. Neglect the weight of any gas column.

The liquid is pushed **down** on the high-pressure side. If the open limb stands higher, the measured pressure is above atmospheric.

If the reference limb is sealed and evacuated ($p_{ref}=0$), the reading is absolute pressure.

> [!example] Compressed air tank
> Gauge pressure 2 bar, mercury manometer: $h=\dfrac{2\times10^5}{13\,600\times9.81}=\boxed{1.50\text{ m}}$.

> [!example] Mercury reading 0.9 m, open limb higher
> $p_{gauge}=13\,600\times9.81\times0.9=1.20\times10^5$ Pa and $p_{abs}=2.20\times10^5$ Pa (with $p_{atm}=10^5$).
> With water instead, $h=13.6\times0.9=12.24$ m. This is why mercury is used for large pressures and water for small ones.

Related: [[Hydrostatic Pressure]], [[Pitot-Static Tube]], [[Venturi and Orifice Meters]]
