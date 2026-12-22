---
tags: [fluids, inviscid, method, exam]
week: 3
aliases: [Momentum equation (1D), Pipe bend, Jet impingement]
---
# Force–momentum equation

Part of [[Inviscid Flow MOC]] · [[Fluids Week 03 - Momentum and Stream Function]] · L6

> [!key] Newton's second law for steady flow
> $$\sum F_x=\sum\dot M_{x,out}-\sum\dot M_{x,in}=\dot m\,(U_{x2}-U_{x1})$$
> The same holds for $y$ and $z$. $\sum F$ is the total force **on the fluid**.

## Recipe
1. Draw a control volume cutting the inlet and outlet. Set axes along the inlet flow.
2. Continuity → outlet speed. Bernoulli → outlet pressure.
3. Pressure forces push **inwards** on both cut faces: $p_1A_1$ and $p_2A_2$.
4. Apply the equation in $x$ and in $y$.
5. The force on the pipe is equal and opposite to the force on the fluid.

## Pipe bend through angle $\theta$
With $F_x,F_y$ the forces of the **fluid on the pipe** ($F_x$ along the inlet flow, $F_y$ on the outside of the bend, opposite to the turn):
$$F_x=p_1A_1-p_2A_2\cos\theta-\dot m(u_2\cos\theta-u_1)$$
$$F_y=p_2A_2\sin\theta+\dot m\,u_2\sin\theta$$
$$F=\sqrt{F_x^2+F_y^2},\qquad\alpha=\tan^{-1}(F_y/F_x)$$

> [!example] 60° reducing bend
> Air, $\rho=1.23$, $d=0.3\to0.15$ m, $u_1=50$ m/s, $p_1=10^5$ Pa.
> - $u_2=50\times4=200$ m/s, $\dot m=1.23\times0.0707\times50=4.35$ kg/s
> - $p_2=10^5+\tfrac12(1.23)(50^2-200^2)=7.69\times10^4$ Pa
> - $F_x=7069-680-4.35(100-50)=6171$ N
> - $F_y=(7.69\times10^4\times0.01767+4.35\times200)\sin60°=1930$ N
> - $F=\boxed{6466\text{ N at }17.4°}$ to the original flow direction ✓

> [!info] Gauge or absolute?
> The example uses the pressure as given, so it is the force from the air inside only. For the force on the pipe **supports**, use gauge pressures, because the atmosphere pushes on the outside.

## Jet hitting a plate
A jet of mass flow $\dot m$ and speed $V$ meets a plate at angle $\theta$ (between jet and plate). Without friction:
$$F_n=\dot mV\sin\theta,\qquad F_t=0$$

Related: [[Bernoulli's Equation]], [[Navier-Stokes Equations]] (the same law for a fluid particle)
