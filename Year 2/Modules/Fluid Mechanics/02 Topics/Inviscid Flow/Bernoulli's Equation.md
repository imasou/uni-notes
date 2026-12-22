---
tags: [fluids, inviscid, method, exam]
week: 2
aliases: [Bernoulli, Dynamic pressure, Total pressure, Stagnation pressure]
---
# Bernoulli's equation

Part of [[Inviscid Flow MOC]] · [[Fluids Week 02 - Atmosphere and Bernoulli]] · L5

> [!key] Along a streamline
> $$p+\tfrac12\rho U^2+\rho gz=\text{constant}$$
> Valid only for **steady, inviscid, incompressible** flow.

| Term | Name |
|---|---|
| $p$ | static pressure |
| $\tfrac12\rho U^2$ | dynamic pressure |
| $\rho gz$ | hydrostatic pressure |
| sum | total pressure |

Each term is energy per unit volume, so this is a form of the energy equation. For gases the $\rho gz$ term is usually dropped:
$$p_1+\tfrac12\rho U_1^2=p_2+\tfrac12\rho U_2^2$$
Fast flow means low static pressure, and slow flow means high static pressure.

## Recipe
1. Choose two points on one streamline. Pick points where something is known (a free surface has $p=p_{atm}$, a large tank has $U\approx0$, a free jet has $p=p_{atm}$).
2. Write Bernoulli and cancel what is equal.
3. If two speeds are unknown, add [[Continuity Equation|continuity]].

## Worked example: draining tank
An open tank holds 10 m of water. A 10 mm pipe leaves it 0.1 m above the base. Find the jet velocity and mass flow.

Both points are at $p_{atm}$ and the surface is effectively still:
$$U=\sqrt{2g(z_1-z_2)}=\sqrt{2\times9.81\times9.9}=\boxed{13.94\text{ m/s}}$$
$$\dot m=\rho AU=1000\times\tfrac{\pi}{4}(0.01)^2\times13.94=\boxed{1.09\text{ kg/s}}$$

> [!example] Narrowing tube
> Air ($\rho=1.225$) flows at 5 m/s through a 0.1 m pipe that narrows to 0.08 m. Continuity gives $U_2=5(0.1/0.08)^2=7.81$ m/s, and Bernoulli gives $p_1-p_2=\tfrac12(1.225)(7.81^2-5^2)=22.1$ Pa.

> [!warning] When it fails
> Inside boundary layers and wakes, across pumps or fans, across shocks, and at $M>0.3$. For fast gas flow use the compressible form in [[Compressible Flow Basics]].

Related: [[Pitot-Static Tube]], [[Venturi and Orifice Meters]], [[Flow over a Cylinder]]
