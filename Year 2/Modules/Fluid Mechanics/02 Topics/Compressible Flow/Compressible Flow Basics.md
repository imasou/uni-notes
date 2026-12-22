---
tags: [fluids, compressible, derivation, exam]
week: 10
aliases: [Compressible Bernoulli equation, Adiabatic process]
---
# Compressible flow basics

Part of [[Compressible Flow MOC]] · [[Fluids Week 10 - Compressible Flow]] · L20

Flow is **compressible** when density changes matter, roughly $M>0.3$. It matters in high-speed flight, gas turbines, nozzles and high-pressure gas pipes.

| Process | Relation |
|---|---|
| Any state (ideal gas) | $p=\rho RT$ |
| Isothermal | $p/\rho=$ constant |
| Adiabatic, reversible (isentropic) | $p/\rho^\gamma=$ constant, $\gamma=1.4$ for air |

> [!key] The three equations
> **Continuity:** $\rho AV=$ constant, or $\dfrac{dV}V+\dfrac{dA}A+\dfrac{d\rho}\rho=0$
> **Euler:** $\dfrac{dp}\rho+V\,dV+g\,dz=0$
> **Compressible Bernoulli:** $\dfrac\gamma{\gamma-1}\dfrac p\rho+\dfrac{V^2}2+gz=$ constant

## From Euler to Bernoulli
Integrate $\int dp/\rho$:
- $\rho$ constant: $\dfrac p\rho+\dfrac{V^2}2+gz=$ constant, the usual [[Bernoulli's Equation]].
- $p=k\rho^\gamma$: $\displaystyle\int\frac{dp}\rho=\int k\gamma\rho^{\gamma-2}\,d\rho=\frac{\gamma}{\gamma-1}\frac p\rho$, which gives the compressible form.

Since $\dfrac{\gamma}{\gamma-1}\dfrac p\rho=c_pT$, it says $c_pT+\tfrac12V^2=$ constant: total enthalpy is conserved.

Related: [[Speed of Sound and Mach Cone]], [[Isentropic Relations]], [[Energy Equation (Fluids)]]
