---
tags: [maths2, pdes, definitions]
week: 6
aliases: [Partial differential equation]
---
# PDE basics

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] (L16) · HELM 25.1

A **partial differential equation** involves partial derivatives of one dependent variable with respect to **two or more** independent variables (space only, or space and time).

Notation: $u_x=\dfrac{\partial u}{\partial x}$, $u_{xx}=\dfrac{\partial^2u}{\partial x^2}$, $u_t$, $u_{tt}$, …

## Verifying a solution
Differentiate and substitute. Examples (all of **product form**, which motivates [[Separation of Variables (PDEs)]]):
- $u=\sin x\cosh y$: $u_{xx}=-\sin x\cosh y$, $u_{yy}=\sin x\cosh y$ ⇒ $u_{xx}+u_{yy}=0$ — solves [[Laplace's Equation]].
- $u = e^{-k\pi^2t}\sin\pi x$: $u_{xx}=-\pi^2u$, $u_t=-k\pi^2u$ ⇒ $u_{xx}=\tfrac1ku_t$ — solves the [[Heat Equation]].
- $u=u_0\sin\frac{\pi x}{L}\cos\frac{\pi ct}{L}$ solves the [[Wave Equation]].
- $u=x^2-y^2$ also solves Laplace but is **not** a product $X(x)Y(y)$ — not every solution separates.

## ODE results you need (from [[Second-Order Linear ODEs]])
> [!key] Key point
> - $y' = ky \Rightarrow y = Ae^{kx}$. (e.g. $y'=-2y$, $y(0)=3 \Rightarrow y=3e^{-2x}$.)
> - $y''-n^2y=0 \Rightarrow y=Ae^{nx}+Be^{-nx}=C\cosh nx+D\sinh nx$. (e.g. $y''-4y=0$.)
> - $y''+n^2y=0 \Rightarrow y=A\cos nx+B\sin nx$. (e.g. $y''+9y=0 \Rightarrow A\cos3x+B\sin3x$.)
> - $y''=0 \Rightarrow y = A+Bx$.
