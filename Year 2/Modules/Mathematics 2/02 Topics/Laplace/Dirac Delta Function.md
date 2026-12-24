---
tags: [maths2, laplace, signals, definitions]
week: 2
aliases: [Delta function, Impulse function, Sifting property]
---
# Dirac delta (impulse) function

Part of [[Laplace MOC]] · [[Maths 2 Week 02 - Laplace Transform]] (L6) · recap [[Maths 2 Week 03 - Laplace for ODEs and Systems]] (L7)

## As a limit of pulses
Model a sharp blow (hammer, lightning, switching surge) starting at $t=d$, lasting $a$, height $b$:
$$b\big[u(t-d)-u(t-d-a)\big].$$
The effect depends on the **area** $ab$, not on the height. Take $b=1/a$ (area always 1) and let $a\to0$: the pulse becomes a spike at $t=d$, written $\delta(t-d)$.

The pointwise limit doesn't exist as an ordinary function; $\delta$ is defined by what it does under an integral:
$$\delta(t-d)=0\ (t\ne d),\qquad \int_{-\infty}^{\infty}\delta(t-d)\,dt = 1.$$

## Sifting property
$$\int_{\alpha}^{\beta} f(t)\,\delta(t-d)\,dt = f(d)\quad\text{if } \alpha<d<\beta\ (\text{else } 0).$$

## Laplace transform
$$\mathcal{L}\{\delta(t-d)\} = \int_0^\infty e^{-st}\delta(t-d)\,dt = e^{-sd},\qquad \mathcal{L}\{\delta(t)\}=1.$$

## In convolution
$\delta * f = f$ (identity), $\delta(t-t_1)*f = f(t-t_1)$ (shift/replicate) → [[Convolution]], [[Sampling and Aliasing]].

## In systems
Response to $\delta(t)$ with zero ICs = **impulse response** $h(t)$, and $\tilde h(s)$ is the [[Transfer Functions|transfer function]].

Example: spring–mass $x''+4x = \delta(t-2)$, $x(0)=x'(0)=0$ ⇒ $X=\dfrac{e^{-2s}}{s^2+4}$ ⇒ $x = \tfrac12\sin\big(2(t-2)\big)u(t-2)$: at rest until struck at $t=2$, then oscillates.
