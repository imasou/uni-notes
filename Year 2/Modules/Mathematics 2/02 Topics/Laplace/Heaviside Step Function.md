---
tags: [maths2, laplace, signals, definitions]
week: 2
aliases: [Unit step function, u(t), Causal functions]
---
# Heaviside (unit) step function

Part of [[Laplace MOC]] · [[Maths 2 Week 02 - Laplace Transform]] · HELM 20.1

$$u(t) = \begin{cases}0 & t<0\\ 1 & t\ge 0\end{cases}\qquad u(t-a)=\begin{cases}0 & t<a\\ 1 & t\ge a\end{cases}$$

**Causal function**: $f(t)=0$ for $t<0$. Any $f(t)$ is made causal as $f(t)\,u(t)$. All one-sided Laplace work assumes causal functions.

## Switching
- Switch **on** at $t=a$: $f(t)\,u(t-a)$ — e.g. $\sin t\cdot u(t-1)$ is zero until $t=1$.
- **Pulse** on $[a,b)$: $u(t-a)-u(t-b)$.
- Turn $f$ on during $[1,3)$ only: $f(t)\big[u(t-1)-u(t-3)\big]$.
- **Delayed** (shifted) function: $f(t-a)\,u(t-a)$ — the whole graph moved right by $a$. Not the same as $f(t)u(t-a)$!

## Transforms
$$\mathcal{L}\{u(t)\}=\frac1s,\qquad \mathcal{L}\{u(t-a)\}=\frac{e^{-as}}{s},\qquad \mathcal{L}\{f(t-a)u(t-a)\}=e^{-as}F(s).$$

> [!tip] Rewriting for the second shift theorem
> To transform $g(t)u(t-a)$, write $g(t)$ in terms of $(t-a)$ first.
> e.g. $t\,u(t-2) = \big[(t-2)+2\big]u(t-2) \Rightarrow \mathcal{L} = e^{-2s}\left(\frac1{s^2}+\frac2s\right)$.

Related: [[Dirac Delta Function]] (the "derivative" of $u$), [[Laplace Transform]]
