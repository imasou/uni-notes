---
tags: [maths2, odes, application, circuits]
week: 1
aliases: [Low-pass filter, RC filter]
---
# RC circuit as a high-cut (low-pass) filter

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · uses HELM 12.6 (impedance)

**Problem.** Series RC circuit driven by $v_i e^{j\omega t}$:
$$R\frac{dq}{dt} + \frac qC = v_i e^{j\omega t}.$$
High-cut frequency: where $|v_C|/|v_i| = 1/\sqrt2$.

## (a) Steady state from the ODE
Try $q = c_0 e^{j\omega t}$ (a [[Particular Integrals|particular integral]]): $Rj\omega c_0 + c_0/C = v_i$, so
$$q = \frac{Cv_i}{1+jRC\omega}e^{j\omega t},\quad v_C = \frac qC = \frac{v_i}{1+jRC\omega}e^{j\omega t},\quad v_R = R\frac{dq}{dt}=\frac{jRC\omega\, v_i}{1+jRC\omega}e^{j\omega t}.$$

## (b) Same result via impedances
$Z_R = R$, $Z_C = -\dfrac{j}{\omega C}$, $i = \dfrac{v_ie^{j\omega t}}{R - j/(\omega C)}$, then $v_C = Z_C i$, $v_R = Z_R i$ — identical to (a).

## (c) $R=1\,\mathrm{k\Omega}$, $C=1\,\mathrm{\mu F}$ ($RC=10^{-3}$)
$$\frac{|v_C|}{|v_i|} = \frac{1}{\sqrt{10^{-6}\omega^2+1}}$$
| $\omega$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|---|
| $\lvert v_C\rvert/\lvert v_i\rvert$ | 0.99995 | 0.995 | 0.707 | 0.0995 | 0.01 | 0.001 |

## (d) High-cut frequency
$\dfrac{1}{\sqrt{10^{-6}\omega^2+1}}=\dfrac1{\sqrt2} \Rightarrow \omega_{hc} = 1000\ \mathrm{rad/s}$, so
$$f_{hc} = \frac{\omega_{hc}}{2\pi} \approx 159\ \text{Hz}.$$
In general $\omega_{hc} = 1/RC$. Low frequencies pass ($\approx1$), high frequencies are cut ($\to0$).
