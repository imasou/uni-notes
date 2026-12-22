---
tags: [fluids, viscous, derivation, exam]
week: 9
aliases: [Flow between parallel plates, Channel flow]
---
# Plane Poiseuille flow

Part of [[Viscous Flows MOC]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]] · L19

Two fixed plates at $y=\pm h$ with a constant pressure gradient (negative for flow in $+x$).

> [!key] Result
> $$u=\frac1{2\mu}\frac{dp}{dx}(y^2-h^2),\qquad u_{max}=-\frac{h^2}{2\mu}\frac{dp}{dx},\qquad u_{max}=1.5\,\bar u$$

## Derivation
1. As in [[Couette Flow]], $u=u(y)$ only.
2. $x$-momentum: $\dfrac{d^2u}{dy^2}=\dfrac1\mu\dfrac{dp}{dx}$.
3. Integrate twice: $u=\dfrac1{2\mu}\dfrac{dp}{dx}y^2+C_1y+C_2$.
4. $u(\pm h)=0$ gives $C_1=0$, $C_2=-\dfrac{h^2}{2\mu}\dfrac{dp}{dx}$.

**Mean velocity:**
$$\bar u=\frac1{2h}\int_{-h}^hu\,dy=-\frac{h^2}{3\mu}\frac{dp}{dx}=\tfrac23u_{max}$$

## Follow-up quantities
- Stress at the lower wall: $\tau_w=\mu\left.\dfrac{du}{dy}\right|_{-h}=-h\dfrac{dp}{dx}$
- Stream function ($\psi=0$ at the centre): $\psi=\dfrac1{2\mu}\dfrac{dp}{dx}\left(\dfrac{y^3}3-h^2y\right)$
- Vorticity: $\omega=-\dfrac1\mu\dfrac{dp}{dx}\,y$, largest at the walls
- Velocity potential: **does not exist**, because the flow is rotational

Related: [[Hagen-Poiseuille Flow]], [[Circulation and Vorticity]]
