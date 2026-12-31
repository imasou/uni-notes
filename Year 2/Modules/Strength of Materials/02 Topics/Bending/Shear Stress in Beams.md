---
tags: [som, bending, method, exam]
week: 7
aliases: [Transverse shear stress, Combined bending and shear]
---
# Shear stress in beams

Part of [[Bending MOC]] · [[SoM Week 07 - Bending Stress and Deflection]] · L21

> [!key]
> $$\tau=\frac{VQ_z}{I_zb}$$
> $Q_z$: static moment, about the neutral axis, of the area **beyond** the level considered. $b$: width at that level.

| Section | $\tau_{max}$ (at the neutral axis) |
|---|---|
| Rectangle | $\dfrac{3V}{2A}$ |
| Solid circle | $\dfrac{4V}{3A}$ |
| I-beam | about $\dfrac V{A_{web}}$ |

For a rectangle the distribution is a parabola: $\tau(y)=\dfrac{6V}{bh^3}\left(\dfrac{h^2}4-y^2\right)$. It is zero at the top and bottom, exactly where bending stress is greatest.

> [!example] Web of an I-beam
> Flanges 200 × 20, web 10 × 200 mm, $I_z=1.037\times10^8$ mm⁴, $V=100$ kN.
> Flange only: $Q=200(20)(110)=4.40\times10^5$, so $\tau=\boxed{42.4\text{ MPa}}$ at the top of the web.
> Adding half the web: $Q=4.90\times10^5$ mm³, so $\tau_{max}=\boxed{47.2\text{ MPa}}$.
> The web carries about 91% of the shear force and the flanges most of the moment.

## Combined stress at a point
Away from the top, bottom and neutral axis both stresses act together, so use [[Principal Stresses]] with $\sigma_x=My/I$, $\sigma_y=0$ and $\tau_{xy}$.

## Worked example: cantilever
Rectangle 50 × 200 mm, 160 kN down at the free end. Point A is 750 mm from the free end and 40 mm above the neutral axis.

- $I=33.3\times10^6$ mm⁴, $\lvert M\rvert=120$ kN m (hogging, so tension above the axis)
- $\sigma_x=\dfrac{120\times10^6\times40}{33.3\times10^6}=\boxed{144\text{ MPa}}$
- $\tau=\dfrac{6\times160\,000}{50\times200^3}(100^2-40^2)=\boxed{20.2\text{ MPa}}$
- $\sigma_{1,2}=72\pm\sqrt{72^2+20.2^2}=\boxed{146.8,\ -2.8\text{ MPa}}$ at 7.8°

Related: [[Bending Stress]], [[Area Properties]]
