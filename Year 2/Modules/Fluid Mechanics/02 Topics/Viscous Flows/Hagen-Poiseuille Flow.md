---
tags: [fluids, viscous, derivation, exam]
week: 9
aliases: [Laminar pipe flow, Poiseuille's law]
---
# Hagen–Poiseuille flow

Part of [[Viscous Flows MOC]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]] · L19

Fully developed laminar flow in a round pipe of radius $R$.

> [!key] Result
> $$v_x=-\frac1{4\mu}\frac{dp}{dx}(R^2-r^2),\qquad v_{max}=-\frac{R^2}{4\mu}\frac{dp}{dx}=2\,\bar v$$

## Derivation
1. Fully developed and symmetric: only $v_x(r)$ is non-zero.
2. Momentum: $\dfrac\mu r\dfrac{d}{dr}\left(r\dfrac{dv_x}{dr}\right)=\dfrac{dp}{dx}$.
3. Integrate twice: $v_x=\dfrac{r^2}{4\mu}\dfrac{dp}{dx}+C_1\ln r+C_2$.
4. $v_x$ is finite at $r=0$, so $C_1=0$. No slip at $r=R$ gives $C_2=-\dfrac{R^2}{4\mu}\dfrac{dp}{dx}$.

**Mean velocity:**
$$\bar v=\frac1{\pi R^2}\int_0^Rv_x\,2\pi r\,dr=\tfrac12v_{max}$$

**Flow rate and wall shear:**
$$\dot Q=-\frac{\pi R^4}{8\mu}\frac{dp}{dx},\qquad\lvert\tau_w\rvert=\frac R2\left\lvert\frac{dp}{dx}\right\rvert$$
Doubling the radius gives 16 times the flow for the same pressure gradient.

> [!warning] Plates or pipe?
> $u_{max}/\bar u$ is **1.5** between plates and **2** in a pipe. The factor in front is $1/2\mu$ for plates and $1/4\mu$ for a pipe.

Related: [[Plane Poiseuille Flow]], [[Laminar, Turbulent and Transition]]
