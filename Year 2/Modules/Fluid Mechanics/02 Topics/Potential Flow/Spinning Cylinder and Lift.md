---
tags: [fluids, potential-flow, method, exam]
week: 5
aliases: [Kutta-Joukowsky theorem, Magnus effect, Lift]
---
# Spinning cylinder and lift

Part of [[Potential Flow MOC]] · [[Fluids Week 05 - Lift and Flow Measurement]] · L10

> [!key] Kutta–Joukowsky theorem
> $$L=-\rho U\Gamma\quad\text{(per unit span)}$$
> With $\Gamma$ positive anticlockwise and the flow left to right, **clockwise** circulation ($\Gamma<0$) gives upward lift. It holds for any body shape, including an aerofoil.

Add a vortex to the cylinder flow:
$$\psi=U\sin\theta\left(r-\frac{R^2}{r}\right)-\frac{\Gamma}{2\pi}\ln\frac{r}{r_0}$$

On the surface $r=R$:
$$v_r=0,\qquad v_t=-2U\sin\theta+\frac{\Gamma}{2\pi R},\qquad C_p=1-\left(2\sin\theta-\frac{\Gamma}{2\pi UR}\right)^2$$

## Stagnation points
Set $v_t=0$:
$$\sin\theta=\frac{\Gamma}{4\pi UR}$$
- $\lvert\Gamma\rvert<4\pi UR$: two points on the surface.
- $\lvert\Gamma\rvert=4\pi UR$: they merge at the top or bottom.
- $\lvert\Gamma\rvert>4\pi UR$: one stagnation point, off the surface.

> [!example] $R=0.2$ m, $\Gamma=-20$ m²/s, $U=10$ m/s, $\rho=1.225$
> $L=-1.225\times10\times(-20)=\boxed{245\text{ N/m}}$ upwards.
> $\sin\theta=\dfrac{-20}{4\pi\times10\times0.2}=-0.796$. The reference angle is 52.7°, so $\theta=180°+52.7°=\boxed{232.7°}$ and $360°-52.7°=\boxed{307.3°}$.
> Both are on the underside, as expected for upward lift.

**Why it lifts:** spin speeds up the flow on one side and slows it on the other, and Bernoulli turns that into a pressure difference. This is the Magnus effect, and it curves a football. On a finite wing the circulation leaves at the tips as wing-tip vortices.

Related: [[Circulation and Vorticity]], [[Flow over a Cylinder]]
