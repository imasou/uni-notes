---
tags: [maths2, odes, definitions]
week: 1
---
# ODE terminology

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]]

- **Ordinary differential equation (ODE)**: a relation between a function of a **single** variable and its derivatives. (Several independent variables → [[PDE Basics|PDE]].)
- **Order**: the order of the highest derivative.
- **Linear**: the dependent variable and its derivatives appear only to the **first power**, and there are **no products** of them (e.g. no $y\,y'$, no $\cos y$).
- **Homogeneous** (for linear ODEs): right-hand side is zero, e.g. $ay''+by'+cy=0$.
- **Constant coefficient**: coefficients of $y, y', y''$ are constants.
- **Initial value problem (IVP)**: ODE + condition(s) at one point, e.g. $y(0)=y_0$. **Boundary value problem**: conditions at two points.
- **General solution**: contains $n$ arbitrary constants for an $n$-th order ODE. **Particular solution**: constants fixed by conditions.

## Examples from lectures
| Equation | Order | Linear? |
|---|---|---|
| $\dfrac{d^2y}{dx^2} - \left(\dfrac{dy}{dx}\right)^2 = x$ | 2 | No — $(y')^2$ |
| $\dfrac{d^2x}{dt^2} = \left(\dfrac{dx}{dt}\right)^2 + 3x$ | 2 | No |
| $\dfrac{dy}{dt} + \cos y = 0$ | 1 | No — $\cos y$ |
| $\dfrac{dy}{dt} + y^2 = 4$ | 1 | No — $y^2$ |
| $L\dfrac{di}{dt} + Ri = E\cos\omega t$ | 1 | Yes |
| $x\dfrac{d^2y}{dx^2}+2y=0$ | 2 | Yes, but **not** constant coefficient |
