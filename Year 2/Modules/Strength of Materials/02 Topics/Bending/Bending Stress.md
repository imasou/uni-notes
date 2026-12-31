---
tags: [som, bending, method, exam]
week: 7
aliases: [Flexure formula, Neutral axis, Section modulus]
---
# Bending stress

Part of [[Bending MOC]] · [[SoM Week 07 - Bending Stress and Deflection]] · L20

> [!key] Flexure formula
> $$\frac1\rho=\frac M{EI_z},\qquad\sigma=\frac{My}{I_z},\qquad\sigma_{max}=\frac{\lvert M\rvert\,y_{max}}{I_z}=\frac{\lvert M\rvert}S,\qquad S=\frac{I_z}{y_{max}}$$
> $y$ is measured from the **neutral axis**, which passes through the centroid.

**Derivation:** plane sections stay plane, so $\varepsilon=y/\rho$. Then $\sigma=Ey/\rho$. Zero axial force puts the neutral axis at the centroid. $M=\int\sigma y\,dA=EI/\rho$.

Stress is zero at the neutral axis and largest at the fibre furthest from it.

| Section | $S$ |
|---|---|
| Rectangle | $bh^2/6$ |
| Solid circle | $\pi d^3/32$ |

## Recipe: strength check
1. Bending moment diagram, giving $\lvert M\rvert_{max}$.
2. Centroid and $I_z$ ([[Area Properties]]).
3. $y_{max}$ to the furthest fibre.
4. $\sigma_{max}\le\sigma_Y/n$.

## Worked example: inverted T-beam
A 4 m simply supported beam with 6 kN at 1 m from A and 10 kN at 1 m from B. The section is the one in [[Area Properties]], with $\sigma_Y=240$ MPa and $n=2$.

- $R_A=7$, $R_B=9$ kN. $M=7$ kN m under the 6 kN load and $\boxed{M_{max}=9\text{ kN m}}$ under the 10 kN load.
- $y_{max}=150-52.5=97.5$ mm (top of the web)
- $M_{allow}=\dfrac{120\times14.72\times10^6}{97.5}=\boxed{18.1\text{ kN m}}>9$, so it is **safe**
- Largest stress: $\dfrac{9\times10^6\times97.5}{14.72\times10^6}=\boxed{59.6\text{ MPa}}$, compression at the top. The bottom has 32.1 MPa tension.

I-sections put material in the flanges, far from the neutral axis, where it works hardest.

Related: [[Shear Stress in Beams]], [[Shear Force and Bending Moment Diagrams]]
