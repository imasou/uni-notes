---
tags: [som, fundamentals, statics, method]
week: 1
aliases: [Free body diagram, Reactions, Method of joints]
---
# Statics review

Part of [[SoM Fundamentals MOC]] · [[SoM Week 01 - Forces and Stress]] · self-study guide

> [!key] Equilibrium in a plane
> $$\sum F_x=0,\qquad\sum F_y=0,\qquad\sum M_O=0$$
> Three equations, so at most three unknown reactions for each free body.

| Support | Reactions |
|---|---|
| Roller or smooth surface | 1 force, normal to the surface |
| Pin | 2 force components |
| Fixed (built in) | 2 force components + 1 moment |
| Cable or two-force member | 1 force along its own line |

## Recipe
1. Isolate the body. Draw it alone, with every load and every reaction.
2. Assume a direction for each unknown. A negative answer means it acts the other way, not that you made a mistake.
3. Replace a distributed load by its resultant: area of the load diagram, acting at its centroid.
4. Take moments about a point where unknowns meet, so they drop out.
5. Check with an equation you have not used.

## Trusses
- Members carry axial force only. Take **tension positive**: draw every unknown pulling away from the joint.
- **Joints:** start where only two members are unknown. Good for finding all forces.
- **Sections:** cut through three members or fewer. Good for one particular member.
- **Zero-force member:** at an unloaded joint with two members in line and a third at an angle, the third carries no force.

> [!example] Beam reactions
> A 4 m simply supported beam carries 6 kN at 1 m from A and 10 kN at 1 m from B.
> Moments about A: $4R_B=6\times1+10\times3$, so $R_B=9$ kN. Then $R_A=16-9=7$ kN.
> Check about B: $4R_A=6\times3+10\times1=28$ ✓.

Related: [[Internal Forces]], [[Shear Force and Bending Moment Diagrams]]
