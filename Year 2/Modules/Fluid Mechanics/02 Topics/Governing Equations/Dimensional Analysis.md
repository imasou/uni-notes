---
tags: [fluids, similarity, method, exam]
week: 6
aliases: [Buckingham pi theorem, Buckingham's theorem, Dimensionless groups]
---
# Dimensional analysis

Part of [[Governing Equations MOC]] · [[Fluids Week 06 - Similarity and Mass Conservation]] · L12

> [!key] Buckingham's $\pi$ theorem
> A relation between $n$ variables containing $j$ basic dimensions can be written with
> $$k=n-j$$
> independent dimensionless groups $\pi_1,\dots,\pi_k$.

Every term in a physical equation has the same dimensions (dimensional homogeneity), so dividing by one term makes the whole equation dimensionless.

## Recipe
1. List all $n$ variables with dimensions in $M,L,T$ (and temperature if needed).
2. $j$ = number of different basic dimensions. $k=n-j$.
3. Choose $j$ repeating variables that contain all the dimensions between them and do not form a group on their own.
4. Combine each remaining variable with powers of the repeating ones and solve for the powers.

## Worked example: Bernoulli
$p+\tfrac12\rho U^2+\rho gz=$ constant.

| Variable | $p$ | $\rho$ | $U$ | $g$ | $z$ |
|---|---|---|---|---|---|
| Dimensions | $ML^{-1}T^{-2}$ | $ML^{-3}$ | $LT^{-1}$ | $LT^{-2}$ | $L$ |

$n=5$, $j=3$, so $k=2$. Repeating variables $\rho,U,z$:

- $\pi_1=p\,\rho^aU^bz^c$: $M$ gives $a=-1$, $T$ gives $b=-2$, $L$ gives $c=0$, so $\pi_1=\dfrac{p}{\rho U^2}$
- $\pi_2=g\,\rho^aU^bz^c$: $a=0$, $b=-2$, $c=1$, so $\pi_2=\dfrac{gz}{U^2}$

Dividing Bernoulli by $\rho U^2$ gives $\pi_1+\tfrac12+\pi_2=\dfrac{\text{const}}{\rho U^2}$ ✓.

## Why it is useful
- Fewer experiments: vary a group instead of each variable.
- One graph covers every scale and fluid, for example $C_D$ against $Re$.
- It gives the matching rules for models: [[Dynamic Similarity]].

Related: [[Dynamic Similarity]], [[Navier-Stokes Equations]]
