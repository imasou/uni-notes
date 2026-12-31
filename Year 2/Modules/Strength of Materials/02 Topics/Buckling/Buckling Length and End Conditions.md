---
tags: [som, buckling, method, exam]
week: 8
aliases: [Equivalent buckling length, Effective length]
---
# Buckling length and end conditions

Part of [[Buckling MOC]] · [[SoM Week 08 - Castigliano and Buckling]] · L27

> [!key]
> $$P_{cr}=\frac{\pi^2EI_{min}}{\ell_b^2}$$
> $\ell_b$ is the distance between points of zero moment in the buckled shape.

| Ends | $\ell_b$ | $P_{cr}$ compared with pinned–pinned |
|---|---|---|
| Pinned–pinned | $\ell$ | 1 |
| Fixed–free | $2\ell$ | 1/4 |
| Fixed–fixed | $\ell/2$ | 4 |
| Fixed–pinned | $\ell/\sqrt2\approx0.7\ell$ | 2 |

If the ends or $I$ differ between two planes, calculate both planes and take the lower $P_{cr}$.

## Worked example: guyed post
A steel tube ($E=200$ GPa, 40/30 mm, 2.1 m high) is fixed at the base. Two cables hold the top, anchored 2.0 m either side. Find the allowable cable tension for $n=3$.

- The cables stop the top moving but not rotating, so it is **fixed–pinned** in that plane.
- $I=85\,903$ mm⁴, $\ P_{cr}=\dfrac{2\pi^2EI}{\ell^2}=76.9$ kN
- $P_{allow}=76.9/3=25.6$ kN
- $\tan\beta=2.0/2.1$, so $\beta=43.6°$ and $2T\cos\beta=P$: $\ T=\boxed{17.7\text{ kN}}$

> [!example] Rigid bar on two columns
> A bar is hinged at A on identical pinned columns at $a$ and $2a$, with $W$ at $4a$. Collapse needs **both** columns at $P_{cr}$:
> $P_{cr}a+2P_{cr}a=4Wa$, so $W=\tfrac34P_{cr}=\boxed{\dfrac{3\pi^2EI}{4\ell^2}}$.
> The far column buckles first, at $W=0.625P_{cr}$, so base a safe design on that.

Related: [[Euler Buckling]], [[Slenderness and Plastic Buckling]]
