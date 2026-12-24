---
tags: [maths2, signals, application]
week: 4
aliases: [Aliasing, Nyquist]
---
# Sampling and aliasing

Part of [[Laplace MOC]] · [[Maths 2 Week 04 - Convolution and Transfer Functions]] (L10)

- Sampling every $T$ seconds = multiplying the signal by an **impulse train** $\sum_k\delta(t-kT)$.
- Product in time ⇔ [[Convolution]] in frequency. The impulse train's spectrum is another impulse train (spacing $f_s=1/T$), so
$$X_s(f) = \frac1T\sum_k X(f-kf_s)$$
— the spectrum is **replicated** at every multiple of $f_s$ (convolution with shifted deltas replicates).
- Bandwidth $B$: if $f_s>2B$ the copies are separate; if $f_s<2B$ they **overlap = aliasing**, and high frequencies masquerade as low ones.

> [!key] Nyquist
> Avoid aliasing by sampling at $f_s > 2f_{\max}$, or low-pass filter before sampling (e.g. an [[RC Circuit High-Cut Filter]]).

## Examples
- **Wagon wheel** (film at 24 fps, 6 spokes): wheel turning $50^\circ$/frame looks like $-10^\circ$/frame — slowly backwards. At $60^\circ$/frame (4 rev/s) it appears to stand still. Apparent speed $f_{app}=f_{rot}-k\dfrac{f_s}{N}$ with $|f_{app}|\le\dfrac{f_s}{2N}$.
- **News-reader's checked sweater**: fine pattern sampled on a pixel grid → colour banding.
- **Numbers**: $\cos\!\big(2\pi\cdot9\cdot\tfrac n{10}\big)=\cos\!\big(2\pi\cdot1\cdot\tfrac n{10}\big)$ — 9 cycles/unit sampled at 10/unit looks like 1 cycle/unit.
