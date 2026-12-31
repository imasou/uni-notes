---
tags: [som, bending, deflection, reference, exam]
week: 7
aliases: [Standard deflections, Superposition method]
---
# Superposition and standard deflections

Part of [[Bending MOC]] · [[SoM Week 07 - Bending Stress and Deflection]] · L22, L25

> [!key] On the formula sheet (magnitudes)
> | Beam and load | Deflection | Slope |
> |---|---|---|
> | Cantilever, end force $F$ | $\dfrac{F\ell^3}{3EI}$ | $\dfrac{F\ell^2}{2EI}$ |
> | Cantilever, end moment $M_0$ | $\dfrac{M_0\ell^2}{2EI}$ | $\dfrac{M_0\ell}{EI}$ |
> | Cantilever, uniform $w$ | $\dfrac{w\ell^4}{8EI}$ | $\dfrac{w\ell^3}{6EI}$ |
> | Simply supported, central $F$ | $\dfrac{F\ell^3}{48EI}$ | $\dfrac{F\ell^2}{16EI}$ |
> | Simply supported, uniform $w$ | $\dfrac{5w\ell^4}{384EI}$ | $\dfrac{w\ell^3}{24EI}$ |
> | Simply supported, $M_0$ at B | $\dfrac{M_0\ell^2}{16EI}$ (mid-span) | $\dfrac{M_0\ell}{6EI}$ (A), $\dfrac{M_0\ell}{3EI}$ (B) |

Cantilever values are at the free end. Simply supported deflections are at mid-span and slopes at the supports.

**Superposition:** the beam equation is linear, so deflections from separate loads add. Decide the sign of each by looking at the beam.

> [!example] Cantilever loaded at $a<\ell$
> At the load: $v=\dfrac{Fa^3}{3EI}$, slope $=\dfrac{Fa^2}{2EI}$. Beyond the load the beam is straight, so
> $$v_{tip}=\frac{Fa^3}{3EI}+\frac{Fa^2}{2EI}(\ell-a)=\boxed{\frac{Fa^2(3\ell-a)}{6EI}}$$
> With $a=\ell$ this returns $F\ell^3/3EI$ ✓.

Related: [[Beam Deflection by Integration]], [[Statically Indeterminate Beams]]
