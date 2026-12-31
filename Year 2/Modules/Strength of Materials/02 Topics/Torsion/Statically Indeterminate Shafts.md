---
tags: [som, torsion, indeterminate, method, exam]
week: 6
aliases: [Composite shaft, Shaft fixed at both ends]
---
# Statically indeterminate shafts

Part of [[Torsion MOC]] · [[SoM Week 06 - Power, Shafts and Beam Diagrams]] · L16

> [!key] Two standard types
> | | Fixed at both ends (series) | Core + tube (parallel) |
> |---|---|---|
> | Equilibrium | $T_A+T_B=T_0$ | $T_1+T_2=T$ |
> | Compatibility | total twist = 0 | same twist $\varphi$ |
> | Result | solve for $T_A,T_B$ | $T_i=T\dfrac{G_iI_{p,i}}{\sum GI_p}$, $\ \varphi=\dfrac{T\ell}{\sum GI_p}$ |

## Example 1: solid and tubular parts, both ends fixed
$D=50$ mm. AE is solid and EB is a tube with $d=30$ mm. $T_0=2.5$ kN m acts at C. AC = 500, CE = 400, EB = 400 mm.

- $I_1=6.136\times10^5$ mm⁴ (solid), $I_2=5.341\times10^5$ mm⁴ (tube)
- Zero total twist: $\dfrac{T_A(500)}{I_1}=T_B\left(\dfrac{400}{I_1}+\dfrac{400}{I_2}\right)$
- With $T_A+T_B=2500$: $\ \boxed{T_A=1581,\ T_B=919\text{ N m}}$
- $\tau_{AC}=\boxed{64.4}$, $\ \tau_{CE}=\boxed{37.5}$, $\ \tau_{EB}=\boxed{43.0\text{ MPa}}$

$G$ cancels because the material is the same throughout.

## Example 2: steel core in an aluminium tube
Core 40 mm ($G=80$ GPa), tube 60/40 mm ($G=27$ GPa), 1 m long, $T=2$ kN m.

- $G_sI_s=2.011\times10^{10}$, $G_tI_t=2.757\times10^{10}$ N mm²
- $\boxed{T_s=843,\ T_t=1157\text{ N m}}$
- $\tau_s=\boxed{67.1}$, $\ \tau_t=\boxed{34.0\text{ MPa}}$, $\ \varphi=\dfrac{2\times10^6\times1000}{4.768\times10^{10}}=\boxed{0.042\text{ rad}}$

The aluminium carries more torque although steel is stiffer, because it lies further from the axis.

Related: [[Statically Indeterminate Bars]], [[Angle of Twist]]
