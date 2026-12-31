---
tags: [som, buckling, method, exam]
week: 9
aliases: [Buckling factor of safety, Column design]
---
# Buckling design

Part of [[Buckling MOC]] · [[SoM Week 09 - Buckling Design]] · L28

> [!key]
> $$n=\frac{P_{cr}}{P_{allow}},\qquad\sigma_{allow}=\frac{\sigma_{cr}}n$$
> Buckling uses higher factors than yielding because it is sudden and sensitive to imperfections. A common structural value is $n=2.5$. For steel the notes also suggest $n=2+0.015\lambda$ for $\lambda<100$ and $n=3.5$ for $\lambda\ge100$. Use the value in the question if one is given.

## Sizing a column
1. Assume it is slender: $I\ge\dfrac{nP\ell_b^2}{\pi^2E}$.
2. Choose a section and round up.
3. Calculate $\lambda$. If $\lambda<\lambda_0$ the assumption was wrong, so redo it with $\sigma_{cr}=a-b\lambda$.

> [!example] Solid strut
> 20 kN, pinned, 2 m, $E=206$ GPa, $n=3.5$: $I\ge1.377\times10^5$ mm⁴, $d\ge40.9$ mm. Choose $\boxed{42\text{ mm}}$.
> Check: $\lambda=2000/10.5=190>100$ ✓. The stress is only 14.4 MPa, so buckling governs completely.

## Worked example: bar heated between two walls
Steel, pinned at both ends, 20 × 45 mm, $E=206$ GPa, $\sigma_p=200$ MPa, $\alpha=12\times10^{-6}$.

- Restrained heating gives a compressive stress $E\alpha\Delta T$ ([[Thermal Stress]]).
- Set it equal to $\pi^2E/\lambda^2$: $\ \boxed{\Delta T_{cr}=\dfrac{\pi^2}{\alpha\lambda^2}}$. $E$ cancels.
- Elastic buckling needs $E\alpha\Delta T\le\sigma_p$, so $\Delta T\le\boxed{80.9\text{ K}}$.
- With $\sigma_Y=305$, $a=460$, $b=2.57$ MPa: $\lambda_1=\dfrac{460-305}{2.57}=60.3$. Weak axis $r_g=20/\sqrt{12}=5.77$ mm, so below $\ell=\boxed{348\text{ mm}}$ the bar yields without buckling.

## Making a column stronger
- Shorten it or brace it halfway (four times the load).
- Fix the ends.
- Move material outwards: a tube beats a solid bar of equal area.
- Make $I$ equal about both axes.
- Changing to a stronger steel does not help a slender column, since $E$ is about the same.

Related: [[Slenderness and Plastic Buckling]], [[Tensile Test and Factor of Safety]]
