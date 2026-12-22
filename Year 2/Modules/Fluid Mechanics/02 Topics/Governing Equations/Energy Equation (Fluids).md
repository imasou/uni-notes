---
tags: [fluids, governing-equations]
week: 7
aliases: [Conservation of energy (fluids), Specific enthalpy, Total enthalpy]
---
# Energy equation

Part of [[Governing Equations MOC]] · [[Fluids Week 07 - Momentum and Energy Equations]] · L15

> [!key] First law for a control volume
> $$\frac{dE_t}{dt}=\dot Q+\dot W$$
> $\dot Q$ is heat **into** and $\dot W$ is work **done on** the fluid.

Energy per unit mass: $E=e+\tfrac12V^2$ (potential energy usually ignored). In differential form:
$$\frac{\partial(\rho E)}{\partial t}+\nabla\cdot(\rho\mathbf VE)=\nabla\cdot(k\nabla T)-\nabla\cdot(p\mathbf V)+\Phi$$

| Term | Meaning |
|---|---|
| $\partial(\rho E)/\partial t$ | energy building up in the volume |
| $\nabla\cdot(\rho\mathbf VE)$ | energy carried out by the flow |
| $\nabla\cdot(k\nabla T)$ | heat conduction, from Fourier's law $\mathbf q=-k\nabla T$ |
| $-\nabla\cdot(p\mathbf V)$ | work done by pressure |
| $\Phi$ | work done by viscous stresses |

Radiation is neglected.

## Useful energy variables
- Specific enthalpy $h=e+\dfrac p\rho$
- Specific total enthalpy $H=h+\tfrac12V^2$
- For steady adiabatic flow $H$ is constant, which leads to the stagnation temperature in [[Isentropic Relations]].

Related: [[Navier-Stokes Equations]], [[Compressible Flow Basics]]
