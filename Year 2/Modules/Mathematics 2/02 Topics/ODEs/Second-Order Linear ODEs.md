---
tags: [maths2, odes, second-order, method, exam]
week: 1
aliases: [Complementary function, Auxiliary equation, Characteristic equation]
---
# Second-order linear ODEs (constant coefficients)

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · HELM 19.3 · Exam Problem 1b

$$a\frac{d^2y}{dx^2}+b\frac{dy}{dx}+cy = f(x)\qquad(a,b,c \text{ constants})$$

> [!key] General solution
> $$y(x) = y_{cf}(x) + y_p(x)$$
> $y_{cf}$ = complementary function = general solution of the **homogeneous** equation ($f\equiv0$), **two** arbitrary constants. $y_p$ = any [[Particular Integrals|particular integral]], **no** constants.

## Complementary function
If $y_1,y_2$ are linearly independent solutions of the homogeneous equation, $y_{cf} = C_1y_1 + C_2y_2$.

Try $y=e^{kx}$: $e^{kx}(ak^2+bk+c)=0$, giving the **auxiliary equation**
$$ak^2+bk+c=0.$$

| Roots | Condition | $y_{cf}$ |
|---|---|---|
| Real, distinct $k_1\ne k_2$ | $b^2>4ac$ | $Ae^{k_1x}+Be^{k_2x}$ |
| Repeated $k$ | $b^2=4ac$ | $(A+Bx)e^{kx}$ |
| Complex $\alpha\pm i\beta$ | $b^2<4ac$ | $e^{\alpha x}(A\cos\beta x + B\sin\beta x)$ |

Special cases (used constantly in [[Separation of Variables (PDEs)|PDEs]]):
- $y''-n^2y=0 \Rightarrow y=Ae^{nx}+Be^{-nx} = C\cosh nx + D\sinh nx$
- $y''+n^2y=0 \Rightarrow y = A\cos nx + B\sin nx$

### Why complex roots give cos/sin
$Ce^{(\alpha+i\beta)x}+De^{(\alpha-i\beta)x} = e^{\alpha x}\big[(C+D)\cos\beta x + i(C-D)\sin\beta x\big]$ by Euler's formula; rename $A=C+D$, $B=i(C-D)$.

### Why repeated roots give $xe^{kx}$
With $y=xe^{k_1x}$: $ay''+by'+cy = x\,e^{k_1x}(ak_1^2+bk_1+c) + e^{k_1x}(2ak_1+b) = 0$, since $k_1$ is a root and $k_1=-b/2a$.

## Worked examples
- $y''-6y'+8y=0$: $k^2-6k+8=0$, $k=2,4$: $y=Ae^{2x}+Be^{4x}$.
- $y''-y'-6y=0$: $k=3,-2$: $y=Ae^{3x}+Be^{-2x}$.
- $y''-3y'+2y=0$: $k=1,2$: $y=Ae^x+Be^{2x}$.
- $y''+3y'-10y=0$: $k=2,-5$: $y=Ae^{2x}+Be^{-5x}$.
- $y''+4y=0$: $k=\pm2i$: $y=A\cos2x+B\sin2x$.
- $y''+2y'+4y=0$: $k=-1\pm i\sqrt3$: $y=e^{-x}(A\cos\sqrt3x+B\sin\sqrt3x)$.
- $y''+8y'+16y=0$: $k=-4$ (repeated): $y=(A+Bx)e^{-4x}$.

## Full IVP procedure
1. Auxiliary equation → $y_{cf}$.
2. Trial function → $y_p$ (see [[Particular Integrals]]).
3. $y = y_{cf}+y_p$.
4. **Then** apply $y(0)$, $y'(0)$ to find $A$, $B$.

Worked exam example: [[Maths 2 Problem Set 2 - Worked Solutions#Problem 1(b)]].
