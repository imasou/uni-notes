---
tags: [som, axial, plasticity, method, exam]
week: 5
aliases: [Limit load, Plastic collapse, Residual stress]
---
# Elastoplastic bars

Part of [[Tension and Compression MOC]] · [[SoM Week 05 - Limit Load, Vessels and Torsion]] · L12

**Model:** stress rises along $E\varepsilon$ up to $\sigma_Y$, then stays at $\sigma_Y$ while strain grows (elastic–perfectly plastic).

> [!key] Two loads to find
> - **First yield $P_Y$:** the most stressed bar reaches $\sigma_Y$. Use the elastic indeterminate solution.
> - **Limit load $P_{limit}$:** enough bars have yielded for the structure to collapse. Set the yielded bars to $\sigma_YA$ and use **equilibrium only**.

An indeterminate structure has a reserve, $P_{limit}>P_Y$. A determinate one has none.

## Worked example: three-bar system
A vertical bar and two bars at $\alpha=45°$ either side hang from a ceiling and meet at A, where $P$ pulls down. Each is 25 mm square with $\sigma_Y=248$ MPa.

Elastic: compatibility $\delta_1=\delta\cos\alpha$ gives $F_1=F\cos^2\alpha$, so $P=F(1+2\cos^3\alpha)$.

- Yield force of one bar: $248\times625=155$ kN
- First yield (middle bar): $P_Y=155(1+2\cos^345°)=\boxed{264.6\text{ kN}}$
- Collapse (all bars at 155 kN): $P_{limit}=155(1+2\cos45°)=\boxed{374.2\text{ kN}}$, 41% higher

## Residual stresses
Unloading is **elastic**. Subtract the elastic solution for the same load:
- Middle bar: $155-\dfrac{374.2}{1.707}=-64.2$ kN (compression)
- Side bars: $155-\dfrac{374.2}{1.707}\times0.5=+45.4$ kN
- Check: $-64.2+2(45.4)\cos45°=0$ ✓

Related: [[Statically Indeterminate Bars]], [[Tensile Test and Factor of Safety]]
