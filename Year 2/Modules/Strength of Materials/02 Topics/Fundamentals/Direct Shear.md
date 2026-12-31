---
tags: [som, fundamentals, method, exam]
week: 1
aliases: [Single shear, Double shear, Average shear stress]
---
# Direct shear

Part of [[SoM Fundamentals MOC]] · [[SoM Week 01 - Forces and Stress]] · L2

> [!key] Average shear stress in a connection
> $$\tau_m=\frac V{A_s}$$
> $A_s$ is the **total sheared area**: one pin section in single shear, two in double shear.

| Connection | Sheared area |
|---|---|
| Pin or bolt, single shear | $\pi d^2/4$ |
| Pin or bolt, double shear | $2\times\pi d^2/4$ |
| Punched hole, plate thickness $t$ | $\pi dt$ |
| Glued lap joint | overlap length × width |

## Worked example: scissor-jack pin
A jack carries $W=3500$ N. Its two arms meet the head at a pin in double shear. The arm angle varies from 15° to 80°, and $\tau_{allow}=30$ MPa. Find the pin diameter.

1. **Worst case:** a flat arm must push hardest, so use $\theta=15°$.
2. Vertical balance of the head: $2R_A\sin\theta=W$, so $R_A=\dfrac{3500}{2\sin15°}=6762$ N.
3. Double shear: $\tau_m=\dfrac{R_A}{2\pi d^2/4}\le30$, so
$$d\ge\sqrt{\frac{2R_A}{\pi\tau_{allow}}}=\sqrt{\frac{2\times6762}{30\pi}}=\boxed{12.0\text{ mm}}$$

> [!warning] Round up
> The exact value is 11.98 mm. The slides round to 11.9 mm, which is slightly too small. Always round a minimum size up.

Related: [[Stress]], [[Tensile Test and Factor of Safety]]
