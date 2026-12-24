---
tags: [maths2, numerical, method]
week: 5
aliases: [Trapezoidal method, Implicit trapezium]
---
# Trapezium method

Part of [[Numerical Methods MOC]] · [[Maths 2 Week 05 - Numerical Methods]] (L15)

## Trapezium rule (intermezzo)
$$\int_a^b f(x)\,dx \approx \tfrac12(b-a)\big(f(a)+f(b)\big)$$
Replace the curve by its chord; error = region between chord and curve.

## Derivation
Integrate the ODE over one step:
$$y(t_{n+1})-y(t_n)=\int_{t_n}^{t_{n+1}} f(t,y(t))\,dt.$$
- Approximate the integral by a **rectangle** $hf_n$ → [[Euler's Method]] (explicit; misses the area above the rectangle, $O(h^2)$/step).
- Approximate by a **trapezium** $\tfrac h2(f_n+f_{n+1})$ → trapezium method ($O(h^3)$/step):

$$\boxed{y_{n+1}=y_n+\frac h2\big(f(t_n,y_n)+f(t_{n+1},y_{n+1})\big)}$$

$y_{n+1}$ appears on both sides → **implicit**. In general solve for it each step (bisection, Newton–Raphson, or predictor–corrector). For linear $f$, just rearrange.

## Worked examples
**$y'=\dfrac1{t+1}$, $y(0)=1$, $h=0.2$** ($f$ independent of $y$, no implicitness issue):
$y_1 = 1+0.1(1+\tfrac1{1.2}) = 1.183333$; $y_2 = 1.183333+0.1(\tfrac1{1.2}+\tfrac1{1.4})=1.338095$. (Exact $1+\ln1.4=1.336472$.)

**$y'=2-2y$, $y(0)=2$, $h=0.1$:**
$y_{n+1}=y_n+0.05(4-2y_n-2y_{n+1}) \Rightarrow 1.1\,y_{n+1}=0.9\,y_n+0.2$.
$y_1=1.818182$, $y_2=1.669421$ (exact $1+e^{-2t}$: 1.818731, 1.670320).

**$y'=t-y$, $y(0)=2$, $h=0.125$:**
$(1+\tfrac h2)y_{n+1}=(1-\tfrac h2)y_n+\tfrac h2(t_n+t_{n+1})$
$y_1=1.772059$, $y_2=1.585640$ (exact $t-1+3e^{-t}$: 1.772491, 1.586402).
At $t=1$ with $h=0.25$: Euler error ≈ 0.154, trapezium error ≈ 0.0058.

**LR circuit $i'=1000-100i$, $i(0)=0$, $h=0.001$:**
$1.05\,i_{n+1}=0.95\,i_n+1$ ⇒ $i_1=0.952381$, $i_2=1.814059$ (exact $10(1-e^{-100t})$: 0.951626, 1.812692).

See [[Order of Accuracy and Stability]] for why it's worth the extra work.
