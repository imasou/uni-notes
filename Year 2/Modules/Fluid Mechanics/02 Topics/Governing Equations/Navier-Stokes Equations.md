---
tags: [fluids, governing-equations, exam]
week: 7
aliases: [Navier-Stokes, Euler equations, Momentum equation (differential)]
---
# Navier–Stokes equations

Part of [[Governing Equations MOC]] · [[Fluids Week 07 - Momentum and Energy Equations]] · L14

> [!key] Incompressible, constant viscosity ($x$-direction, gravity ignored)
> $$\rho\Big(\underbrace{\frac{\partial u}{\partial t}}_{\text{unsteady}}+\underbrace{u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}+w\frac{\partial u}{\partial z}}_{\text{convective acceleration}}\Big)=\underbrace{-\frac{\partial p}{\partial x}}_{\text{pressure}}+\underbrace{\mu\Big(\frac{\partial^2u}{\partial x^2}+\frac{\partial^2u}{\partial y^2}+\frac{\partial^2u}{\partial z^2}\Big)}_{\text{viscous}}$$

It is Newton's second law per unit volume: **mass × acceleration = net force**. Write the same with $v$ and $\partial p/\partial y$, or $w$ and $\partial p/\partial z$, for the other two directions.

## General form
$$\frac{\partial(\rho\mathbf V)}{\partial t}+\nabla\cdot(\rho\mathbf V\mathbf V)=-\nabla p+\nabla\cdot\boldsymbol\tau+\rho\mathbf g$$

| Force | Type | Term |
|---|---|---|
| Pressure | surface, normal to the face | $-\nabla p$ |
| Viscous | surface, normal and shear | $\nabla\cdot\boldsymbol\tau$ (nine components, symmetric) |
| Gravity | volume | $\rho\mathbf g$, usually small in aerodynamics |

Viscous stresses in a Newtonian fluid, for example:
$$\tau_{xy}=\tau_{yx}=\mu\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right),\qquad\tau_{xx}=2\mu\frac{\partial u}{\partial x}-\tfrac23\mu\,\nabla\cdot\mathbf V$$

## Simplifications
```mermaid
flowchart LR
  NS[Navier-Stokes] -->|"no viscosity"| E[Euler]
  E -->|"steady, constant density, along a streamline"| B[Bernoulli]
  NS -->|"thin layer near a wall"| BL[Boundary layer equations]
  NS -->|"parallel flow"| P[Couette and Poiseuille]
```

> [!tip] Exam wording
> If asked to "explain the terms", name each group, say what it represents physically, and state which assumptions the equation needs: incompressible, constant viscosity, no body force.

Related: [[Energy Equation (Fluids)]], [[Boundary Layer Equations]], [[Couette Flow]], [[Plane Poiseuille Flow]]
