---
tags: [maths2, odes, modelling, application]
week: 1
---
# Newton's law of cooling

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · reused in [[Initial Value Problems]]

> The rate of cooling of a liquid is proportional to the difference between its temperature and the ambient temperature.

Let $\theta(t)$ = liquid temperature, $\theta_s$ = surroundings, $\theta_0=\theta(0)$.

$$\frac{d\theta}{dt} = -k(\theta-\theta_s),\qquad \theta(0)=\theta_0,\quad k>0\ (\text{units } \mathrm{s}^{-1})$$

The minus sign: if $\theta>\theta_s$ the temperature falls.

## Solution ([[Separation of Variables (ODEs)|separable]])
$$\int\frac{d\theta}{\theta-\theta_s} = -\int k\,dt \;\Rightarrow\; \ln|\theta-\theta_s| = -kt + C \;\Rightarrow\; \theta = \theta_s + e^{C}e^{-kt}$$
Apply $\theta(0)=\theta_0$: $e^C=\theta_0-\theta_s$, so
$$\boxed{\theta(t)=\theta_s+(\theta_0-\theta_s)e^{-kt}}$$

Exponential decay towards $\theta_s$; time constant $1/k$.
