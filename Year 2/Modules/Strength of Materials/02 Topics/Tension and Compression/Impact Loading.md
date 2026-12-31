---
tags: [som, axial, energy, method, exam]
week: 4
aliases: [Impact factor, Dynamic loading, Strain energy (axial)]
---
# Impact loading

Part of [[Tension and Compression MOC]] · [[SoM Week 04 - Indeterminate Bars and Impact]] · L11

> [!key] Weight $P$ falling through $h$ onto a bar
> Work done by the weight = strain energy stored: $P(h+\delta)=\dfrac{EA\delta^2}{2\ell}$, so
> $$\delta=\delta_{st}\left(1+\sqrt{1+\frac{2h}{\delta_{st}}}\right),\qquad\delta_{st}=\frac{P\ell}{EA},\qquad\sigma=\frac{E\delta}\ell$$

- The bracket is the **impact factor**.
- $h=0$ (load applied suddenly) gives a factor of **2**, not 1.
- For $h\gg\delta_{st}$: $\delta\approx\sqrt{2h\delta_{st}}$.
- A longer or more flexible bar sees less stress, because it can absorb more energy.

Assumptions: bar mass ignored, no energy lost, elastic behaviour.

## Horizontal impact
Mass $M$ at speed $v$ hits the end of a bar: $\tfrac12Mv^2=\dfrac{EA\delta^2}{2\ell}$, so
$$\delta=v\sqrt{\frac{M\ell}{EA}},\qquad\lvert\sigma\rvert=v\sqrt{\frac{ME}{A\ell}}$$

## Worked example: bar falling on a cord
A 1 kg rigid bar, 0.5 m long, is hinged at A. A nylon cord (30 mm², 0.25 m, $E=2.1$ GPa) runs from its end B down to C. The bar is lifted until the slack cord goes tight on the far side, then dropped.

- Geometry: $\tan\theta=0.25/0.5$ and the raised bar is at $2\theta=53.1°$. The centre of mass rises $h=0.2$ m and **B rises $2h=0.4$ m**.
- Static: the cord carries $mg/2$, so $\delta_{st}=\dfrac{4.905\times0.25}{2.1\times10^9\times30\times10^{-6}}=1.946\times10^{-5}$ m
- $\delta=\delta_{st}\left(1+\sqrt{1+\dfrac{2(0.4)}{\delta_{st}}}\right)=\boxed{3.97\text{ mm}}$, $\ \sigma=\dfrac{E\delta}b=\boxed{33.3\text{ MPa}}$

> [!warning] Which height?
> Use the drop of the point where the cord is attached (0.4 m), not of the centre of mass (0.2 m). The Lecture 11 slides use 0.2 m and get 2.81 mm and 23.6 MPa. The lecture notes have the corrected values.

Related: [[Axial Deformation]], [[Castigliano's Theorem]]
