---
tags: [maths2, pdes, exam]
week: 6
aliases: [Diffusion equation, Heat conduction equation]
---
# Heat (diffusion) equation

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] (L17–L18) · HELM 25.2–25.3

$$\frac{\partial^2u}{\partial x^2}=\frac1k\frac{\partial u}{\partial t},\qquad k>0 \text{ (diffusivity)}$$

$u(x,t)$ = temperature in a thin insulated bar (or concentration in diffusion). Needs **boundary conditions** (e.g. ends held at 0: $u(0,t)=u(L,t)=0$) and **one initial condition** $u(x,0)=f(x)$.

## Separation of variables
$u=X(x)T(t)$ ⇒ $X''T=\tfrac1kXT'$ ⇒
$$\frac{X''}{X}=\frac{1}{k}\frac{T'}{T}=-\lambda^2$$
(negative constant so $X$ oscillates and can vanish at both ends; also gives decay in time).
- $X''+\lambda^2X=0\Rightarrow X=A\cos\lambda x+B\sin\lambda x$
- $T'=-k\lambda^2T\Rightarrow T=Ce^{-k\lambda^2t}$

With $u(0,t)=u(L,t)=0$: $A=0$, $\sin\lambda L=0\Rightarrow\lambda=\dfrac{n\pi}L$:
$$u(x,t)=\sum_{n=1}^\infty B_n\sin\frac{n\pi x}L\,e^{-kn^2\pi^2t/L^2}$$
$B_n$ from $u(x,0)=f(x)$ (match terms, or Fourier sine series).

## Lecture worked example (L18)
Solve $u_{xx}=u_t$ ($k=1$) on $0<x<3$, $u(0,t)=u(3,t)=0$, $u(x,0)=5\sin(4\pi x)$.
- $\lambda=\dfrac{n\pi}{3}$; the initial condition is a single sine with $\lambda=4\pi$, i.e. $n=12$.
- $B_{12}=5$, all other $B_n=0$.
$$\boxed{u(x,t)=5\sin(4\pi x)\,e^{-16\pi^2t}}$$
Check: BCs ✓ ($\sin12\pi=0$), IC ✓, PDE ✓ ($u_{xx}=-16\pi^2u=u_t$).

The solution decays to 0: the bar cools to the temperature of its ends. Higher modes decay faster ($\propto n^2$).
