---
tags: [som, fundamentals, definitions, exam]
part: 1
aliases: [Stress-strain curve, Yield strength, Allowable stress, Factor of safety]
---
# Tensile test and factor of safety

Part of [[SoM Fundamentals MOC]] · [[SoM Part 01 - Fundamentals]] · L3

## Stress–strain curve of mild steel
| Stage | What happens |
|---|---|
| Proportional, up to $\sigma_p$ | straight line, slope $E$, Hooke's law holds |
| Yield at $\sigma_Y$ | plastic strain begins, with little rise in stress |
| Strain hardening | stress rises again to the ultimate strength $\sigma_u$ |
| Necking | local thinning, engineering stress falls, then fracture |

- Unloading from the plastic range follows a line parallel to the elastic one and leaves **permanent strain**.
- **Ductile** materials (mild steel, aluminium) deform a lot before breaking. Design against yield.
- **Brittle** materials (cast iron, concrete, glass) break with little warning and are much weaker in tension than compression. Design against fracture.
- If there is no clear yield point, use the 0.2% proof stress.
- Typical structural steel: $\sigma_Y=250$ MPa, $\sigma_u=400$ MPa.

> [!key] Factor of safety (ductile)
> $$\sigma_{allow}=\frac{\sigma_Y}n,\qquad n=\frac{\sigma_Y}{\sigma_{max}},\qquad\text{check }\lvert\sigma\rvert_{max}\le\sigma_{allow}$$

$n>1$ covers uncertainty in loads, material, manufacture and the model itself.

> [!warning]
> Compare the **magnitude** of a compressive stress with the allowable value. For slender members in compression, check [[Euler Buckling]] as well, since it often governs.

The first lab is a tensile test with strain gauges.

Related: [[Strain and Hooke's Law]], [[Elastoplastic Bars]]
