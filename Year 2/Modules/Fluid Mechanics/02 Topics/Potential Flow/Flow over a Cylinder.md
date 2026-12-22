---
tags: [fluids, potential-flow, method, exam]
week: 4
aliases: [Cylinder flow, Pressure coefficient, Cp, d'Alembert's paradox]
---
# Flow over a cylinder (doublet in a uniform flow)

Part of [[Potential Flow MOC]] · [[Fluids Week 04 - Elementary Flows]] · L9

> [!key] Results
> $$\psi=U\sin\theta\left(r-\frac{R^2}{r}\right),\qquad R=\sqrt{\frac{C}{2\pi U}}$$
> On the surface: $v_r=0,\quad v_t=-2U\sin\theta,\quad \boxed{C_p=1-4\sin^2\theta}$

## Derivation
1. Add the stream functions: $\psi=Ur\sin\theta-\dfrac{C\sin\theta}{2\pi r}$.
2. $\psi=0$ on the axis and on the circle $r=R$ where $C=2\pi UR^2$. That circle becomes the cylinder.
3. Differentiate: $v_r=U\cos\theta\left(1-\dfrac{R^2}{r^2}\right)$ and $v_t=-U\sin\theta\left(1+\dfrac{R^2}{r^2}\right)$.
4. Bernoulli from far upstream to the surface gives
$$C_p=\frac{p-p_\infty}{\frac12\rho U_\infty^2}=1-\left(\frac{v_t}{U_\infty}\right)^2$$

| Point | $\theta$ | Speed | $C_p$ |
|---|---|---|---|
| Front and rear stagnation points | 180°, 0° | 0 | 1 |
| Free-stream pressure | 30°, 150°, 210°, 330° | $U$ | 0 |
| Top and bottom | 90°, 270° | $2U$ | −3 |

## Theory against experiment
The theoretical pressure is symmetric front to back, so the predicted drag is **zero** (d'Alembert's paradox). In a real flow the boundary layer separates on the rear half, the pressure does not recover, and a low-pressure wake produces form drag. Theory and experiment agree well over the front.

Related: [[Spinning Cylinder and Lift]], [[Flow Separation]], [[Bernoulli's Equation]]
