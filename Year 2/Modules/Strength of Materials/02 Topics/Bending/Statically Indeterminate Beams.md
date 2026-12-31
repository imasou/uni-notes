---
tags: [som, bending, indeterminate, method, exam]
week: 8
aliases: [Propped cantilever, Redundant reaction, Fixed-fixed beam]
---
# Statically indeterminate beams

Part of [[Bending MOC]] · [[SoM Week 08 - Castigliano and Buckling]] · L24–L25

> [!key] Same three ingredients
> equilibrium + **compatibility** (deflection or slope known at the extra support) + load–deflection relation

| Method | How | Good for |
|---|---|---|
| Integration | carry the unknown reaction in $M(x)$ and use the extra boundary condition | the whole curve |
| Superposition | remove the redundant support, find the gap, close it with the reaction | standard load cases |
| Castigliano | $\dfrac{\partial U}{\partial X}=0$ for redundant $X$ | mixed structures (cables, frames) |

## Worked example: propped cantilever, uniform load
Fixed at A, roller at B. Remove B:
$$\underbrace{\frac{w\ell^4}{8EI}}_{\text{down, from }w}=\underbrace{\frac{R_B\ell^3}{3EI}}_{\text{up, from }R_B}\quad\Rightarrow\quad\boxed{R_B=\tfrac38w\ell}$$
Equilibrium: $\boxed{R_A=\tfrac58w\ell}$ and $\boxed{\lvert M_A\rvert=\tfrac18w\ell^2}$, hogging.

## Results worth recognising
| Beam | Result |
|---|---|
| Propped cantilever, moment $M_0$ at the prop | wall moment $M_0/2$ (carry-over of one half), reactions $\pm\dfrac{3M_0}{2\ell}$ |
| Propped cantilever, prop settles by $\delta$, no load | reaction changes by $\dfrac{3EI\delta}{\ell^3}$ |
| Fixed at both ends, central $F$ | end moments $\dfrac{F\ell}8$ (hogging), mid-span $\dfrac{F\ell}8$ (sagging), reactions $F/2$ |

A settled support changes the forces only in an **indeterminate** beam.

> [!example] Beam held by a cable
> Beam ABC, pins at A and B, $AB=BC=\ell$, uniform $w$ along it, with C hung from a cable of length $h$. Moments about B give $R_A=R_C$. Then $\partial U/\partial R_C=0$, with both bending and cable energy, gives
> $$R_C=\frac{3w\ell^4E_cA}{8E_cA\ell^3+12hE_bI}$$
> Check: a rigid cable ($E_cA\to\infty$) gives $\tfrac38w\ell$, the propped cantilever result ✓.

Related: [[Statically Indeterminate Bars]], [[Superposition and Standard Deflections]], [[Castigliano's Theorem]]
