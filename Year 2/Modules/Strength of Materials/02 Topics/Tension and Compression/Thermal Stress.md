---
tags: [som, axial, thermal, method, exam]
week: 4
aliases: [Thermal expansion, Thermal strain, Bolt and sleeve]
---
# Thermal stress

Part of [[Tension and Compression MOC]] · [[SoM Week 04 - Indeterminate Bars and Impact]] · L10

> [!key] Free expansion plus elastic deformation
> $$\delta=\frac{N\ell}{EA}+\alpha\,\Delta T\,\ell$$
> - **Free to expand:** $\varepsilon_T=\alpha\Delta T$ and no stress.
> - **Fully restrained:** $\delta=0$, so $\sigma=-E\alpha\Delta T$. Heating gives compression.

The restrained stress does not depend on length or area. Steel heated by 100 K: $210\,000\times12\times10^{-6}\times100=252$ MPa, about its yield strength.

**With a gap $g$:** first compare $\alpha\Delta T\ell$ with $g$. If the gap does not close, there is no stress. If it does, $\delta=g$.

> [!example] Free copper block
> A 10 mm copper cube is heated by 55 K. Each edge grows by $17\times10^{-6}\times55\times10=\boxed{9.35\ \mu\text{m}}$ and the volume by $3\alpha\Delta T\,V=\boxed{2.81\text{ mm}^3}$. There is no stress.

## Worked example: bolt and sleeve
Steel bolt 400 mm² ($E=210$ GPa, $\alpha=12\times10^{-6}$) in an aluminium sleeve 600 mm² ($E=73$ GPa, $\alpha=23\times10^{-6}$), heated from 20 to 100 °C.

1. Aluminium wants to grow more. The nut stops it, so the sleeve is compressed and the bolt stretched by the same $R$.
2. Compatibility (equal total elongation): $\alpha_{st}\Delta T+\dfrac R{E_{st}A_{st}}=\alpha_{al}\Delta T-\dfrac R{E_{al}A_{al}}$
3. $$R=\frac{(23-12)\times10^{-6}\times80}{\dfrac1{210\,000\times400}+\dfrac1{73\,000\times600}}=\boxed{25.3\text{ kN}}$$
4. Bolt $\boxed{+63.3\text{ MPa}}$, sleeve $\boxed{-42.2\text{ MPa}}$.

> [!warning] Slides and notes disagree
> The Lecture 10 slides print $R=32.24$ kN with 80.6 and 53.7 MPa. The data give 25.3 kN, which is what the printed lecture notes have.

**Common slip:** use the temperature **change** (80 K), not the final temperature.

Related: [[Statically Indeterminate Bars]], [[Buckling Design]] (heated bar between walls)
