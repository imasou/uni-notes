---
tags: [maths2, laplace, signals, systems]
week: 4
aliases: [Impulse response, Block diagrams]
---
# Transfer functions and linear systems

Part of [[Laplace MOC]] · [[Maths 2 Week 04 - Convolution and Transfer Functions]] (L11–L12) · HELM 20.6

## Definition
For a linear constant-coefficient system with input $f(t)$, output $y(t)$, e.g.
$$a y''+by'+cy = f(t),\qquad y(0)=y'(0)=0,$$
transforming gives $(as^2+bs+c)\,\tilde y(s) = \tilde f(s)$.

> [!key] Transfer function
> $$\tilde h(s) = \frac{\tilde y(s)}{\tilde f(s)}\Big|_{\text{zero ICs}} = \frac{1}{as^2+bs+c}$$

- If $f=\delta(t)$ then $\tilde f=1$ and $\tilde y=\tilde h$: $h(t)=\mathcal{L}^{-1}\{\tilde h\}$ is the **impulse response**.
- For any input: $\tilde y = \tilde h\,\tilde f$ ⇒ by the [[Convolution|convolution theorem]]
$$y(t) = \int_0^t h(t-x)\,f(x)\,dx = (h*f)(t).$$
So knowing the impulse response gives the response to **every** input.

## Example
$y''+3y'+2y=f(t)$: $\tilde h=\dfrac{1}{(s+1)(s+2)}=\dfrac1{s+1}-\dfrac1{s+2}$, $h(t)=e^{-t}-e^{-2t}$.
Step input $f=u(t)$: $y=\int_0^t\big(e^{-(t-x)}-e^{-2(t-x)}\big)dx = \tfrac12 - e^{-t}+\tfrac12e^{-2t}$.

## Systems in series (block diagram)
```mermaid
flowchart LR
  F["f(t)"] --> G1["G1(s)"] --> X["x(t)"] --> G2["G2(s)"] --> Y["y(t)"]
```
If $\tilde x = G_1\tilde f$ and $\tilde y = G_2\tilde x$, then
$$\tilde y = G_1(s)\,G_2(s)\,\tilde f(s)$$
— transfer functions of cascaded systems **multiply**. The lecture check: eliminating $x$ from the pair of ODEs (differentiate the second, substitute the first) gives a single higher-order ODE whose transform is the same $s$-relation.

## Stability (bonus)
Poles of $\tilde h$ (roots of $as^2+bs+c$) in the left half-plane ⇒ $h(t)\to0$ ⇒ stable.
