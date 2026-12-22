---
tags: [fluids, boundary-layers, method, exam]
week: 9
aliases: [Flat plate drag, Drag coefficient, Blasius solution]
---
# Flat plate boundary layer and drag

Part of [[Boundary Layers MOC]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]] · L18

> [!key] Zero pressure gradient, $Re_x=\rho U_\infty x/\mu$

| Quantity | Laminar (exact) | Turbulent (empirical) |
|---|---|---|
| $\delta$ | $\dfrac{5.0\,x}{Re_x^{1/2}}$ | $\dfrac{0.37\,x}{Re_x^{1/5}}$ |
| $\delta^*$ | $\dfrac{1.72\,x}{Re_x^{1/2}}$ | $\dfrac{0.0428\,x}{Re_x^{1/5}}$ |
| $\theta$ | $\dfrac{0.664\,x}{Re_x^{1/2}}$ | $\dfrac{0.037\,x}{Re_x^{1/5}}$ |
| $c_f$ | $\dfrac{0.664}{Re_x^{1/2}}$ | $\dfrac{0.0592}{Re_x^{1/5}}$ |
| $H$ | 2.59 | 1.16 |

Laminar $\delta\propto\sqrt x$. Turbulent $\delta\propto x^{4/5}$, which grows faster.

> [!warning] Turbulent $\delta^*$ and $H$
> The slide values (0.0428 and 1.16) do not fit with the usual turbulent $H\approx1.3$–$1.4$. The printed lecture notes use $\delta^*=0.0479x/Re_x^{1/5}$, which gives $H\approx1.29$. Use the values given in the question.

## Skin friction drag
One side of a plate, width $b$, length $l$:
$$D_{sf}=b\int_0^l\tau_w\,dx=\tfrac12\rho_\infty U_\infty^2\,b\int_0^lc_f\,dx$$
Integrating gives the average coefficients, with $D=\tfrac12\rho U_\infty^2\,bl\,C_D$ per side:
$$C_{D,lam}=\frac{1.328}{Re_l^{1/2}},\qquad C_{D,turb}=\frac{0.074}{Re_l^{1/5}}$$

## Worked example: wing as a flat plate
Span 9.4 m, chord 1.78 m, 210 m/s, $\rho=1.225$, $\mu=1.8\times10^{-5}$, assumed laminar.

- $Re_l=\dfrac{1.225\times210\times1.78}{1.8\times10^{-5}}=2.54\times10^7$
- $\delta=\dfrac{5\times1.78}{\sqrt{2.54\times10^7}}=\boxed{1.76\text{ mm}}$
- One side: $D=\tfrac12(1.225)(210^2)(9.4\times1.78)\dfrac{1.328}{\sqrt{2.54\times10^7}}=119$ N
- Both sides: $\boxed{238\text{ N}}$

> [!warning] Two sides
> The formula covers one side. A wing has two, so double it. At this Reynolds number the layer would really be turbulent, and the drag several times larger.

Related: [[Boundary Layer Basics]], [[Displacement and Momentum Thickness]]
