---
tags: [som, fundamentals, method, exam]
week: 2
aliases: [Hooke's law, Young's modulus, Poisson's ratio, Shear modulus]
---
# Strain and Hooke's law

Part of [[SoM Fundamentals MOC]] · [[SoM Week 02 - Strain and Principal Stresses]] · L3

> [!key] Definitions
> $$\varepsilon=\frac\delta\ell,\qquad\nu=-\frac{\varepsilon_{lateral}}{\varepsilon},\qquad\sigma=E\varepsilon,\qquad\tau=G\gamma,\qquad G=\frac E{2(1+\nu)}$$

- $\varepsilon$ has no units. $1\ \mu\varepsilon=10^{-6}$. Elongation is positive.
- $\gamma$ is the change of a right angle, in radians. It is positive when the angle between $+x$ and $+y$ closes.
- Only two of $E,G,\nu$ are independent for an isotropic material.

| Material | $E$ (GPa) | $\alpha$ ($10^{-6}$/K) |
|---|---|---|
| Steel | 190–210 | 11–13 |
| Aluminium | 69–79 | 23 |
| Titanium | 105–120 | – |
| Copper | 117 | 17 |

## Worked example: rod with a hollow segment
An aluminium rod, $D=60$ mm and 420 mm long, is in compression. It is hollow ($d=35$ mm) over 140 mm. A gauge on the hollow part reads $470\times10^{-6}$ (magnitude).

- Same force everywhere, so $\varepsilon\propto1/A$: $\ \varepsilon_s=470\times10^{-6}\times\dfrac{60^2-35^2}{60^2}=\boxed{310\times10^{-6}}$
- Shortening: $470\times10^{-6}(140)+310\times10^{-6}(280)=\boxed{0.153\text{ mm}}$
- If $\sigma\le48$ MPa, the smaller area governs: $P=48\times1865=\boxed{89.5\text{ kN}}$

> [!tip]
> Neither $E$ nor $P$ was needed for the first two parts. Look for quantities that cancel.

Related: [[Hooke's Law for Plane Stress]], [[Axial Deformation]], [[Tensile Test and Factor of Safety]]
