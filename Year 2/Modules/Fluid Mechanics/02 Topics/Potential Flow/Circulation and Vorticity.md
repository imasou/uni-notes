---
tags: [fluids, potential-flow, definitions, exam]
week: 3
aliases: [Vorticity, Circulation, Irrotational flow]
---
# Circulation and vorticity

Part of [[Potential Flow MOC]] · [[Fluids Week 03 - Momentum and Stream Function]] · L7

| Quantity | Definition | Unit | Nature |
|---|---|---|---|
| Circulation $\Gamma$ | $\oint V_t\,ds$ around a closed loop | m²/s | property of a region |
| Vorticity $\omega$ | $\Gamma$ per unit area as area → 0 | s⁻¹ | property of a point |

> [!key] In 2D Cartesian form
> $$\omega=\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y},\qquad \Gamma=\int\omega\,dA$$
> $\omega=0$ everywhere: the flow is **irrotational**. $\omega\neq0$: it is **rotational**.

**Derivation:** go anticlockwise round a small rectangle $dx\times dy$. Use a Taylor expansion for the velocity on each side. The sum is $\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)dx\,dy$.

Vorticity measures the spin of a fluid **element**, not whether the path is curved. A point vortex moves in circles and is still irrotational everywhere except at its centre.

> [!example] Plane Poiseuille flow
> $u=\frac{1}{2\mu}\frac{dp}{dx}(y^2-h^2)$, $v=0$, so $\omega=-\frac{1}{\mu}\frac{dp}{dx}\,y$. It is rotational except on the centreline: viscosity creates vorticity at the walls.

> [!example] $u=2y,\ v=2x$
> $\omega=2-2=0$, so the flow is irrotational and a [[Velocity Potential]] exists.

Related: [[Spinning Cylinder and Lift]] ($L=-\rho U\Gamma$), [[Plane Poiseuille Flow]]
