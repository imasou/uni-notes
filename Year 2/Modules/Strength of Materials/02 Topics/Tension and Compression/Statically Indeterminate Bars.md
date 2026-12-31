---
tags: [som, axial, indeterminate, method, exam]
week: 4
aliases: [Statically indeterminate, Compatibility, Composite bar]
---
# Statically indeterminate bars

Part of [[Tension and Compression MOC]] · [[SoM Week 04 - Indeterminate Bars and Impact]] · L9

> [!key] Three ingredients, every time
> 1. **Equilibrium:** not enough equations on its own.
> 2. **Compatibility:** how the deformations must fit together.
> 3. **Force–deformation:** $\delta=N\ell/EA$ turns step 2 into forces.

Degree of indeterminacy = unknown reactions − equilibrium equations.

## Common cases
| Case | Compatibility | Result |
|---|---|---|
| Bar fixed at both ends, load $P$ at C | $\delta_{AC}+\delta_{CB}=0$ | uniform bar: $\lvert R_A\rvert=P\dfrac{\ell_{CB}}\ell$, $\ \lvert R_B\rvert=P\dfrac{\ell_{AC}}\ell$ |
| Composite bar, parts side by side | same $\delta$ | $W_i=W\dfrac{E_iA_i}{\sum EA}$ |
| Rigid bar hinged at O, two identical bars at $a$ and $\ell$ | $\dfrac{\delta_1}{\delta_2}=\dfrac a\ell$ | force $\propto$ distance from the hinge |

Stiffer parts attract more load.

> [!example] Two pipes between walls
> Pipes with areas $A$ and $2A$, equal length and material, load $P$ at the joint.
> Equilibrium: $R_B+R_D=P$. Compatibility: $\dfrac{R_B\ell}{EA}=\dfrac{R_D\ell}{2EA}$.
> So $\boxed{R_B=\tfrac P3,\ R_D=\tfrac{2P}3}$. The stresses are equal in size and opposite in sign.

> [!example] Concrete with four steel rods
> The total area is 300 mm². The steel must carry a quarter of the load, with $E_{st}=200$, $E_c=25$ GPa.
> $$\frac{200(4A_{st})}{200(4A_{st})+25(300-4A_{st})}=\frac14\Rightarrow A_{st}=3.0\text{ mm}^2,\ d=\boxed{1.95\text{ mm}}$$
> The 800 kN load cancels. The numbers show the method and are not realistic stresses.

> [!warning]
> The compatibility equation must match the directions you assumed. Either take tension positive everywhere, or count each assumed shortening as positive. Do not mix.

Related: [[Misfits and Pre-stress]], [[Thermal Stress]], [[Statically Indeterminate Shafts]], [[Statically Indeterminate Beams]]
