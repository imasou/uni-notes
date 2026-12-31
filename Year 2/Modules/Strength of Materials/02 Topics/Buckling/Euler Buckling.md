---
tags: [som, buckling, derivation, exam]
week: 8
aliases: [Critical load, Euler's formula, Buckling]
---
# Euler buckling

Part of [[Buckling MOC]] · [[SoM Week 08 - Castigliano and Buckling]] · L26

> [!key] Pin-ended column
> $$P_{cr}=\frac{\pi^2EI_{min}}{\ell^2}$$
> The column bends about the axis with the **smallest** $I$.

Buckling is loss of **stability**, not strength. Below $P_{cr}$ a slightly pushed column springs back. Above it, it bends sideways suddenly, often at a stress well below yield.

## Derivation
1. In the bent shape $M=-Pv$.
2. $EIv''=M$ gives $v''+k^2v=0$, with $k^2=\dfrac P{EI}$.
3. $v=A\sin kx+B\cos kx$.
4. $v(0)=0\Rightarrow B=0$. $\ v(\ell)=0\Rightarrow A\sin k\ell=0$.
5. $A=0$ means straight. Otherwise $k\ell=n\pi$, so $P=\dfrac{n^2\pi^2EI}{\ell^2}$. The lowest value, $n=1$, is the critical load.

The shape is half a sine wave. Its amplitude $A$ stays undetermined.

$P_{cr}$ depends on $E$, $I$ and $\ell$, but **not on yield strength**. A stronger steel does not help a slender column.

> [!example] By hand
> A steel rod 6 mm in diameter and 1 m long has $I=63.6$ mm⁴, so $P_{cr}=\boxed{126\text{ N}}$, about 13 kg. A real rod gives way even earlier because it is never perfectly straight. In tension the same rod holds about 7 kN.

Related: [[Buckling Length and End Conditions]]; Mathematics 2: [[Second-Order Linear ODEs]]
