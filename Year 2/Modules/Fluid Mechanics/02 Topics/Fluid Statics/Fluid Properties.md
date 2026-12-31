---
tags: [fluids, statics, definitions]
week: 1
aliases: [Viscosity, Density, Ideal gas law]
---
# Fluid properties

Part of [[Fluid Statics MOC]] · [[Fluids Week 01 - Properties and Statics]] · L2

> [!key] What makes a fluid
> A fluid (liquid or gas) cannot resist a shear stress by static deformation. It keeps deforming for as long as the shear acts.

| Property | Symbol | Unit | Meaning |
|---|---|---|---|
| Pressure | $p$ | Pa = N/m² | normal force per unit area |
| Temperature | $T$ | K | intensity of random molecular motion |
| Density | $\rho$ | kg/m³ | mass per unit volume |
| Dynamic (absolute) viscosity | $\mu$ | kg/(m s) = N s/m² | resistance to shear |
| Kinematic viscosity | $\nu=\mu/\rho$ | m²/s | viscosity per unit density |

## Relations
- Ideal gas: $\dfrac{p}{\rho}=RT$, with $R=287$ J/(kg K) for air and $T$ in kelvin.
- Newton's law of viscosity: $\tau=\mu\,\dfrac{du}{dy}$.
- Gas viscosity **rises** with temperature (more molecular collisions). For air:
$$\mu=1.48\times10^{-6}\,\frac{T^{1.5}}{T+100.4}\quad(T\text{ in K})$$
  This is the form on the course formula sheet. The usual Sutherland constants are $1.458\times10^{-6}$ and $110.4$, which give $\mu\approx1.81\times10^{-5}$ at 20 °C, about 4% lower.
- Liquid viscosity is set by cohesion and usually **falls** as temperature rises.

**Continuum assumption:** properties vary continuously in space. It holds because even $10^{-9}$ mm³ of air contains about $3\times10^7$ molecules.

> [!example] Air at 1 bar and 20 °C
> $\rho=\dfrac{10^5}{287\times293.15}=1.19$ kg/m³. The formula above gives $\mu=1.89\times10^{-5}$ kg/(m s).

> [!warning] Specific gravity
> Specific gravity is density relative to water, so mercury at 13.6 means $\rho=13\,600$ kg/m³.

Related: [[Hydrostatic Pressure]], [[Dynamic Similarity]] (where $\mu$ enters through $Re$), [[Compressible Flow Basics]]
