---
tags: [som, torsion, method, exam]
week: 5
aliases: [Twist angle, Torsional rigidity, Stepped shaft]
---
# Angle of twist

Part of [[Torsion MOC]] · [[SoM Week 05 - Limit Load, Vessels and Torsion]] · L15

> [!key] Same pattern as $N\ell/EA$
> $$\theta=\frac T{GI_p},\qquad\varphi=\frac{T\ell}{GI_p},\qquad\varphi=\sum_i\frac{T_i\ell_i}{G_iI_{p,i}},\qquad\varphi=\int_0^\ell\frac{T(x)}{GI_p(x)}\,dx$$
> The answer is in **radians**. $GI_p$ is the torsional rigidity.

## Recipe
1. Pick a positive sense for torque. Cut each segment and find its **internal** torque with sign.
2. Draw the torque diagram.
3. Add the signed twists, starting from the fixed end.

## Worked example: three torques
Shaft $d=14$ mm, $G=80$ GPa, fixed at A. AB = 0.5 m, BC = 0.3 m, CD = 0.4 m. 60 N m at B and 300 N m at C act one way, 160 N m at the free end D the other way (positive).

| Segment | $T$ (N m) | $\ell$ (mm) |
|---|---|---|
| CD | 160 | 400 |
| BC | 160 − 300 = −140 | 300 |
| AB | −140 − 60 = −200 | 500 |

$I_p=\dfrac{\pi(14)^4}{32}=3771$ mm⁴
$$\varphi_D=\frac{[160(400)-140(300)-200(500)]\times10^3}{80\,000\times3771}=\boxed{-0.259\text{ rad}}\approx-14.8°$$
The minus sign means D turns against its own torque.

> [!info] Then check the stress
> $\tau_{max}=\dfrac{16\times200\times10^3}{\pi(14)^3}=371$ MPa, very high for ordinary steel. A deformation calculated from elastic theory only counts if the shaft stays elastic.

## Tapered shaft
Radius from $r_1$ to $r_2$, single torque:
$$\varphi=\frac{2T\ell}{3\pi G}\,\frac{r_1^2+r_1r_2+r_2^2}{r_1^3r_2^3}$$

**Strain energy:** $U=\dfrac{T^2\ell}{2GI_p}$.

Related: [[Torsion Shear Stress]], [[Statically Indeterminate Shafts]], [[Castigliano's Theorem]]
