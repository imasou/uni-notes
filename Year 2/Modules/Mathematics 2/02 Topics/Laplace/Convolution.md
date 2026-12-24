---
tags: [maths2, laplace, signals, exam]
week: 4
aliases: [Convolution theorem, Convolution integral]
---
# Convolution

Part of [[Laplace MOC]] · [[Maths 2 Week 04 - Convolution and Transfer Functions]] (L10) · HELM 20.5 · Exam Problem 3

## Definition (causal functions)
$$(f*g)(t) = \int_0^t f(t-x)\,g(x)\,dx$$

**Commutative**: substitute $\tau = t-x$ → $f*g = g*f$.

## Convolution theorem
$$\boxed{\mathcal{L}\{f*g\} = F(s)\,G(s)}\qquad\Longleftrightarrow\qquad \mathcal{L}^{-1}\{F(s)G(s)\}=(f*g)(t)$$
Useful for inverting products, e.g. $\mathcal{L}^{-1}\left\{\dfrac{1}{s^2(s+1)}\right\} = t * e^{-t} = \int_0^t (t-x)e^{-x}dx = t-1+e^{-t}$.

## Graphical meaning: flip and slide
- $f(-x)$ = **fold** $f$ in the vertical axis.
- $f(t-x)$ = shift the folded copy **right by $t$**; it's zero for $x>t$.
- $(f*g)(t)$ = **area under the product** $f(t-x)g(x)$.
- As $t$ increases the folded copy slides over $g$.
- Width of $f*g$ = width of $f$ + width of $g$ (e.g. $5+2=7$).

## Worked example — $f=tu(t),\ g=t^2u(t)$
$$(f*g)(t)=\int_0^t (t-x)x^2\,dx = \frac{t\,x^3}{3}-\frac{x^4}{4}\Big|_0^t = \frac{t^4}{12}.$$
Check: $t=1: \tfrac1{12}$, $t=2: \tfrac43$, $t=3: \tfrac{27}4$. Via the theorem: $\dfrac1{s^2}\cdot\dfrac2{s^3}=\dfrac{2}{s^5}\to \dfrac{2t^4}{4!}=\dfrac{t^4}{12}$ ✓.

## Convolution with $\delta$
$$(\delta*f)(t)=\int\delta(t-x)f(x)\,dx = f(t)$$ — $\delta$ is the **identity**.
$$(\delta(\cdot-t_1)*f)(t) = f(t-t_1)$$ — **shifts/replicates** $f$ to $t_1$. Two impulses → two copies. See [[Sampling and Aliasing]].

## Why it matters
- Output of a linear system = impulse response $*$ input → [[Transfer Functions]].
- CNN layers compute $y_i=\sum_k w_kx_{i-k}$ — a discrete convolution (libraries skip the flip: cross-correlation). Transformer attention is a content-dependent weighted sum.
