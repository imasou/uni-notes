---
tags: [maths2, pdes, exam]
week: 6
aliases: [Vibrating string]
---
# Wave equation

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] (L17–L18) · HELM 25.2–25.3

$$\frac{\partial^2u}{\partial t^2}=c^2\frac{\partial^2u}{\partial x^2}\quad\Longleftrightarrow\quad u_{xx}=\frac1{c^2}u_{tt}$$

## Vibrating string
String along $x$, fixed at $x=0$ and $x=L$, deflected and released at $t=0$. $u(x,t)$ = transverse deflection. Applying Newton's law to a small segment gives the wave equation with
$$c^2=\frac{T}{\rho}\quad(T=\text{tension (horizontal component)},\ \rho=\text{mass per unit length}).$$

**Assumptions**: no damping; weight negligible; tension tangential to the string; small transverse oscillations (small deflection and slope).

**Conditions**
- BCs: $u(0,t)=u(L,t)=0$
- ICs: $u(x,0)=f(x)$ (initial position), $u_t(x,0)=g(x)$ (initial velocity) — **two** because second order in $t$.

**Variants**: with weight $u_{tt}=c^2u_{xx}-g$; with damping $u_{tt}=c^2u_{xx}-\kappa u_t$.

## Separation of variables
$u=X(x)T(t)$ ⇒ $\dfrac{X''}{X}=\dfrac{1}{c^2}\dfrac{T''}{T}=-\lambda^2$:
- $X''+\lambda^2X=0$, $T''+c^2\lambda^2T=0$.
- BCs ⇒ $\lambda=\dfrac{n\pi}L$.

$$u(x,t)=\sum_{n=1}^\infty\sin\frac{n\pi x}{L}\left(A_n\cos\frac{n\pi ct}{L}+B_n\sin\frac{n\pi ct}{L}\right)$$
- $u(x,0)=f(x)$ fixes $A_n$; $u_t(x,0)=g(x)$ fixes $B_n$.

## Example: string released from rest
$f(x)=u_0\sin\frac{\pi x}{L}$, $g=0$ ⇒ $B_n=0$, $A_1=u_0$:
$$u(x,t)=u_0\sin\frac{\pi x}L\cos\frac{\pi ct}L$$
— a standing wave, frequency $\dfrac{c}{2L}$ (the fundamental).
