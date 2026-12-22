---
tags: [fluids, viscous, derivation, exam]
week: 9
aliases: [Plane Couette flow]
---
# Couette flow

Part of [[Viscous Flows MOC]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]] · L19

Two wide plates at $y=\pm h$. The top one moves at $V$, the bottom one is fixed, and $dp/dx=0$.

> [!key] Result
> $$u=\frac{V}{2h}(y+h)=\frac V{2h}y+\frac V2$$

## Derivation
1. $v=w=0$, so continuity gives $\partial u/\partial x=0$ and $u=u(y)$.
2. $x$-momentum reduces to $\mu\dfrac{d^2u}{dy^2}=0$, so $u=C_1y+C_2$.
3. $u(h)=V$ and $u(-h)=0$ give $C_1=\dfrac V{2h}$, $C_2=\dfrac V2$.

**Shear stress:** $\tau=\mu\dfrac{du}{dy}=\dfrac{\mu V}{2h}$, the same everywhere. The mean velocity is $V/2$.

Related: [[Plane Poiseuille Flow]], [[Navier-Stokes Equations]]
