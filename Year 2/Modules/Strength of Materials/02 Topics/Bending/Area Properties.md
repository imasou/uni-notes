---
tags: [som, bending, method, exam]
week: 6
aliases: [Centroid, Moment of inertia, Second moment of area, Parallel axis theorem, Radius of gyration]
---
# Area properties

Part of [[Bending MOC]] · [[SoM Week 06 - Power, Shafts and Beam Diagrams]] · L18

> [!key] Definitions
> $$Q_x=\int y\,dA,\qquad y_C=\frac{Q_x}A=\frac{\sum A_iy_{Ci}}{\sum A_i},\qquad I_x=\int y^2\,dA,\qquad r_g=\sqrt{\frac IA}$$
> **Parallel axis theorem:** $I=I_C+Ad^2$, where $I_C$ is about the part's **own** centroid.

| Shape | $I$ about its centroidal axis |
|---|---|
| Rectangle, $b$ parallel to the axis | $bh^3/12$ |
| Solid circle | $\pi d^4/64$ |
| Hollow circle | $\pi(d_2^4-d_1^4)/64$ |

$Q=0$ about any axis through the centroid. For a circle $I_p=2I$.

## Recipe for a composite section
1. Split into rectangles. Holes count as negative areas.
2. Pick a reference edge and find $y_C$.
3. For each part: $I_i=I_{Ci}+A_id_i^2$, where $d_i$ is the distance from the part's centroid to the **section's** centroid.
4. Add.

## Worked example: inverted T
Flange 120 × 30 mm at the bottom, web 30 × 120 mm above.

- $y_C=\dfrac{3600(15)+3600(90)}{7200}=\boxed{52.5\text{ mm}}$ from the bottom
- Flange: $\dfrac{120(30)^3}{12}+3600(37.5)^2=5.33\times10^6$
- Web: $\dfrac{30(120)^3}{12}+3600(90-52.5)^2=9.38\times10^6$
- $I_z=\boxed{14.72\times10^6\text{ mm}^4}$

> [!warning] Slide error
> The Lecture 20 slides use 22.5 mm for the web offset. It should be $90-52.5=37.5$ mm. Their final $M_{allow}=18.1$ kN m is the correct one, matching the $I_z$ above.

Because $I\propto h^3$, a deep section is far stiffer than a wide one with the same area.

Related: [[Bending Stress]], [[Slenderness and Plastic Buckling]] (uses $r_g$)
