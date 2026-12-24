---
tags: [maths2, numerical, method, exam]
week: 5
aliases: [Euler method, Explicit Euler, Forward Euler]
---
# Euler's method

Part of [[Numerical Methods MOC]] · [[Maths 2 Week 05 - Numerical Methods]] (L13–L14) · Exam Problem 3

## Derivation
Forward difference: $\dfrac{y(t+h)-y(t)}{h}\approx f(t,y)$, so
$$\boxed{y_{n+1} = y_n + h\,f(t_n,y_n)},\qquad f_n := f(nh,y_n).$$
Everything on the right is known → **explicit**. Geometrically: a polygon whose sides are tangent to the solution curve through the *current* point (only the first side is tangent to the true $y(t)$). Local truncation error $O(h^2)$ per step; errors accumulate → global error $O(h)$. Round-off adds to it.

## Worked examples
**$y'=-y^2$, $y(0)=0.5$, $h=0.01$.**
$y_1 = 0.5 - 0.01(0.25) = 0.4975$; $y_2 = 0.4975 - 0.01(0.4975^2) = 0.495025$. (Exact $y=1/(t+2)$: 0.497512, 0.495050.)

**$y'=-1/(t+y)^2$, $y(0)=0.9$, $h=0.125$.**
$f_0=-1/0.81=-1.234568 \Rightarrow y_1=0.745679$
$f_1=-1/(0.870679)^2=-1.319119\Rightarrow y_2 = 0.580789$.

**Logistic $y'=2y(1-y)$, $y(0)=1.2$, $h=0.125$.**
$y_1 = 1.2+0.125(2)(1.2)(-0.2)=1.14$; $y_2 = 1.14 + 0.125(2)(1.14)(-0.14) = 1.1001$.

**UK population $P'=2.5\times10^{-3}P$, $P(0)=58.043$ (1996).**
$P_{n+1}=(1+2.5\times10^{-3}h)P_n \Rightarrow P_n=(1+2.5\times10^{-3}h)^n\cdot58.043$.
$h=0.5$ yr, 2050 ⇒ $n=108$: $P_{108}=1.00125^{108}\times58.043\approx 66.4$ million.

**$y'=-y+x+1$, $y(0)=1$, $h=0.2$** (exact $y=x+e^{-x}$):
| $x_n$ | $y_n$ (Euler) | exact | error |
|---|---|---|---|
| 0 | 1 | 1 | 0 |
| 0.2 | 1 | 1.018731 | 0.0187 |
| 0.4 | 1.04 | 1.070320 | 0.0303 |
| 0.6 | 1.112 | 1.148812 | 0.0368 |

Error grows with $n$ (accumulation).

**Exam Problem 3: $y'=t+1-y$, $y(0)=2$** (exact $t+2e^{-t}$) — see [[Maths 2 Problem Set 2 - Worked Solutions#Problem 3]].

## Logistic map: when Euler goes wrong
For $y'=ry(1-y)$, Euler is $y_{n+1}=y_n+hr\,y_n(1-y_n)$ — the logistic map with $R=1+hr$.
- $hr=0.25$: monotone convergence to 1
- $hr=1.5$: oscillating convergence
- $hr=2.3$: period-2 cycle
- $hr=2.8$: chaos

Beyond $hr=2$ the iterates no longer approach the true limit $y=1$ (cf. Robert May, *Nature* 1976). See [[Order of Accuracy and Stability]].
