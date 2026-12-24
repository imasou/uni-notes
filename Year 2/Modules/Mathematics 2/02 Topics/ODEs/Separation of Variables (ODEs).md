---
tags: [maths2, odes, first-order, method]
week: 1
aliases: [Separable ODEs]
---
# Separation of variables (first-order ODEs)

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · HELM 19.2 · Not to be confused with [[Separation of Variables (PDEs)]]

## When it works
The ODE can be written
$$\frac{dy}{dx} = f(x)\,g(y).$$
✅ $y' = x^2y^3$, $y'=y^2\sin x$, $y' = y\ln x$, $y'=x^2/y^2$, $y\,y'+3x=7 \Rightarrow y' = (7-3x)\cdot\tfrac1y$
❌ $y' = x^2+y^3$, $y' = 4x^2+2y^2$ (a **sum**, not a product)

## Method
1. Rearrange: $\dfrac{1}{g(y)}\,dy = f(x)\,dx$.
2. Integrate both sides: $\displaystyle\int\frac{dy}{g(y)}=\int f(x)\,dx + C$ (one constant is enough).
3. Rearrange for $y$ if possible; apply the initial condition.

> [!caution] Lost solutions
> Dividing by $g(y)$ loses any constant solutions with $g(y)=0$ (e.g. $y=0$ for $y'=x^2y^3$).

## Worked example — $y' = x^2y^3$
$$\int y^{-3}\,dy = \int x^2\,dx \Rightarrow -\frac{1}{2y^2} = \frac{x^3}{3}+C \Rightarrow y^2 = \frac{-3}{2x^3+6C}.$$

## Worked example (exam style) — $y' = 2t(y+2),\ y(0)=1$
$$\int\frac{dy}{y+2}=\int 2t\,dt \Rightarrow \ln|y+2| = t^2 + C.$$
$t=0$: $\ln 3 = C$. So $y+2 = 3e^{t^2}$, $\boxed{y = 3e^{t^2}-2}$. See [[Maths 2 Problem Set 2 - Worked Solutions]].

## Substitution trick (non-separable → separable)
$y' = \dfrac{y^2}{x^2}+\dfrac yx+1$ is not separable, but $y = vx$ gives $y' = v + xv'$, so $xv' = v^2+1$, which **is** separable: $\arctan v = \ln|x| + C$, i.e. $y = x\tan(\ln|x|+C)$.

Related: [[Newton's Law of Cooling]], [[Integrating Factor]]
