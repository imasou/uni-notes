---
tags: [som, fundamentals, method, exam]
week: 1
aliases: [Solution chain]
---
# The solution chain

Part of [[SoM Fundamentals MOC]] · [[SoM Week 01 - Forces and Stress]] · L1

> [!key] Every problem follows the same path
> loads → **reactions** → **internal forces** → **stresses** → **strains** → **deformations**
>
> If stuck, ask: *where am I on this chain?*

| Step | Tool |
|---|---|
| Loads to reactions | equilibrium of the whole body |
| Reactions to internal forces | cut, then equilibrium of one piece |
| Internal forces to stresses | section formula ($N/A$, $T\rho/I_p$, $My/I$) |
| Stresses to strains | Hooke's law |
| Strains to deformations | add up along the member |

If there are more unknown reactions than equilibrium equations, the problem is **statically indeterminate**. Go to the deformation end of the chain, write a compatibility condition, and come back.

## Three checks
- **Strength:** maximum stress ≤ allowable stress. Will it break or yield?
- **Stiffness:** maximum deformation ≤ allowable value. Will it deform too much?
- **Stability:** compressive load ≤ allowable value. Will it buckle?

## One pattern for all members
| | Tension/compression | Torsion | Bending |
|---|---|---|---|
| Internal force | $N$ | $T$ | $M$ (and $V$) |
| Stress | $\sigma=\dfrac NA$ | $\tau=\dfrac{T\rho}{I_p}$ | $\sigma=\dfrac{My}{I}$, $\ \tau=\dfrac{VQ}{Ib}$ |
| Stiffness | $EA$ | $GI_p$ | $EI$ |
| Deformation | $\delta=\dfrac{N\ell}{EA}$ | $\varphi=\dfrac{T\ell}{GI_p}$ | $\dfrac{d^2v}{dx^2}=\dfrac M{EI}$ |
| Strain energy | $\dfrac{N^2\ell}{2EA}$ | $\dfrac{T^2\ell}{2GI_p}$ | $\displaystyle\int\dfrac{M^2}{2EI}\,dx$ |

> [!tip] Units
> Work in **N and mm**. Stress then comes out in N/mm² = MPa, and $E$ goes in as MPa (200 GPa = 200 000 MPa).

> [!example] Why the chain matters: a hanging walkway
> In a 1981 hotel collapse, one long hanger rod was swapped for two shorter ones. The material and load were the same, but the load path changed and the upper connection had to carry twice the force. Always redraw the free body diagram after a design change.

Related: [[Internal Forces]], [[Stress]], [[Castigliano's Theorem]]
