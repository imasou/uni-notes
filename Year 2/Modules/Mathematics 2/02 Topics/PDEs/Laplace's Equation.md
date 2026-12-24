---
tags: [maths2, pdes]
week: 6
aliases: [Laplace equation, Potential equation]
---
# Laplace's equation

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] · HELM 25.2–25.3
(Not to be confused with the [[Laplace Transform]].)

$$\frac{\partial^2u}{\partial x^2}+\frac{\partial^2u}{\partial y^2}=0\qquad(\nabla^2u=0)$$

Describes **steady-state** situations: steady temperature in a plate, electrostatic/gravitational potential, irrotational fluid flow. No time ⇒ only **boundary conditions**.

## Separation of variables
$u=X(x)Y(y)$ ⇒ $X''Y+XY''=0$ ⇒
$$\frac{X''}{X}=-\frac{Y''}{Y}=\pm\lambda^2.$$
With constant $-\lambda^2$:
- $X''+\lambda^2X=0 \Rightarrow X=A\cos\lambda x+B\sin\lambda x$
- $Y''-\lambda^2Y=0 \Rightarrow Y=C\cosh\lambda y+D\sinh\lambda y$ (or exponentials)

e.g. $u=\sin x\cosh y$ is the case $\lambda=1$.

## Typical problem
Rectangular plate $0<x<a$, $0<y<b$, three edges at 0, one edge $u(x,b)=f(x)$:
$u(0,y)=u(a,y)=0 \Rightarrow \lambda=\dfrac{n\pi}a$, $X=\sin\frac{n\pi x}a$; $u(x,0)=0\Rightarrow Y=\sinh\frac{n\pi y}{a}$:
$$u=\sum_n K_n\sin\frac{n\pi x}a\sinh\frac{n\pi y}a,$$ with $K_n$ from the remaining edge.
