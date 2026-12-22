---
tags: [fluids, definitions]
week: 1
aliases: [Streamline, Streakline, Pathline, Mach regimes]
---
# Flow lines and flow types

Part of [[Fluid Statics MOC]] · [[Fluids Week 01 - Properties and Statics]] · L2

## Lines in a flow
| Line | Definition |
|---|---|
| Streamline | tangent to the velocity vector at every point, at one instant |
| Streakline | joins all particles that have passed through one given point (dye or smoke) |
| Pathline | the route followed by one particle over time |

All three coincide in **steady** flow. In unsteady flow they generally differ.

No fluid crosses a streamline. A solid boundary is therefore a streamline, and in inviscid flow any streamline can be replaced by a solid wall. That idea is what makes [[Semi-Infinite Body]] and [[Flow over a Cylinder]] work.

## Types of flow
| Pair | Difference |
|---|---|
| Steady / unsteady | variables independent of time / depend on time |
| Inviscid / viscous | viscosity negligible / viscosity matters |
| Incompressible / compressible | density effectively constant / density changes significantly |
| Irrotational / rotational | zero vorticity / non-zero vorticity ([[Circulation and Vorticity]]) |

## Mach number regimes
$M=V/a$, where $a$ is the local speed of sound.

| Mach number | Regime |
|---|---|
| $M<0.3$ | treat as incompressible |
| $0.3<M<0.8$ | compressible, subsonic |
| $0.8<M<1.2$ | transonic |
| $M>1.2$ | supersonic |
| $M>5$ | hypersonic |

> [!info]
> The slides start "supersonic" at $M>1$, which overlaps the transonic band. The strict meaning is $M>1$ everywhere in the flow. Between about 0.8 and 1.2 both subsonic and supersonic regions exist at once.

Related: [[Speed of Sound and Mach Cone]], [[Laminar, Turbulent and Transition]]
