---
tags: [som, axial, indeterminate, method, exam]
week: 4
aliases: [Misfit, Bolt and tube, Pre-stress]
---
# Misfits and pre-stress

Part of [[Tension and Compression MOC]] · [[SoM Week 04 - Indeterminate Bars and Impact]] · L9

In an indeterminate structure, a part of the wrong length creates stress with no external load. In a determinate structure it does not.

> [!key] Bolt through a tube, nut tightened by $n$ turns, thread pitch $p$
> $$\Delta=np=\delta_{bolt}+\delta_{tube},\qquad F=\frac\Delta{\dfrac{\ell_b}{E_bA_b}+\dfrac{\ell_t}{E_tA_t}}$$
> The bolt is in tension and the tube in compression, with the same force $F$.

> [!example] Quarter turn
> Steel bolt 150 mm² (200 GPa), aluminium tube 300 mm² (70 GPa), length 400 mm, pitch 1.5 mm.
> $\Delta=0.375$ mm, so $F=\dfrac{0.375}{1.333\times10^{-5}+1.905\times10^{-5}}=\boxed{11.6\text{ kN}}$.
> Bolt: $\boxed{+77.2\text{ MPa}}$. Tube: $\boxed{-38.6\text{ MPa}}$.

## Rigid bar with one support too long
A rigid bar is hinged at O with identical bars (length $h$) at $a$ and $\ell$. Bar A is too long by $\delta$. Moments about O give $P_Aa=P_B\ell$. Rotation about O gives $\dfrac{\delta-\delta_1}{\delta_2}=\dfrac a\ell$. Then
$$P_A=\frac{\ell^2}{\ell^2+a^2}\frac{EA\,\delta}h\ \text{(compression)},\qquad P_B=\frac{a\ell}{\ell^2+a^2}\frac{EA\,\delta}h\ \text{(tension)}$$

A small $\delta$ is multiplied by $E/h$, so tiny errors can give large stresses. The effect is used on purpose in bolted joints and pre-stressed concrete.

Related: [[Statically Indeterminate Bars]], [[Thermal Stress]]
