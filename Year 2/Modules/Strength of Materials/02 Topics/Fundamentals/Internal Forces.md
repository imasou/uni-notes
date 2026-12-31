---
tags: [som, fundamentals, method, exam]
week: 1
aliases: [Method of sections, Section forces]
---
# Internal forces

Part of [[SoM Fundamentals MOC]] · [[SoM Week 01 - Forces and Stress]] · L2

> [!key] Method of sections
> If the whole body is in equilibrium, so is every piece of it. **Cut** at the section you want, **keep** one side, **replace** the other side by its internal forces, and **balance**.

| Internal force | Symbol | Direction on the cut | Causes |
|---|---|---|---|
| Axial force | $N$ | normal to the cut | tension or compression |
| Shear force | $V$ | in the plane of the cut | shear |
| Torque | $T$ | about the member axis | torsion |
| Bending moment | $M$ | about an axis in the cut | bending |

## Recipe
1. Find the reactions.
2. Make one cut in every region between changes of load or section.
3. Draw the unknown internal forces in their **positive** directions, always the same way ([[SoM Sign Conventions]]).
4. Solve with equilibrium of the simpler side.
5. State the meaning of the sign in words, for example "$N=-50$ kN, so 50 kN compression".

Stresses add up to the internal forces:
$$N=\int_A\sigma\,dA,\qquad V=\int_A\tau\,dA$$

Related: [[Stress]], [[Axial Deformation]], [[Angle of Twist]], [[Shear Force and Bending Moment Diagrams]]
