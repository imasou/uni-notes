---
tags: [fluids, potential-flow, method, exam]
week: 4
aliases: [Half body, Rankine half-body, Source in a uniform stream]
---
# Semi-infinite body (source in a uniform flow)

Part of [[Potential Flow MOC]] · [[Fluids Week 04 - Elementary Flows]] · L9

> [!key] Stream function
> $$\psi=Ur\sin\theta+\frac{q}{2\pi}\theta$$

The streamline that passes through the stagnation point divides source fluid from stream fluid. Replace it with a solid wall and you have a blunt nose that extends to infinity downstream.

## Finding the shape
1. **Stagnation point:** upstream on the axis the source and stream cancel, $U=\dfrac{q}{2\pi r}$, so $x_s=-\dfrac{q}{2\pi U}$.
2. **Dividing streamline:** at $\theta=\pi$, $\psi=\dfrac q2$. Setting $\psi=\tfrac q2$ everywhere gives
$$y=\frac{q}{2\pi U}(\pi-\theta)$$
3. **Full thickness** (both halves):

| Where | $\theta$ (upper half) | Thickness |
|---|---|---|
| above the source, $x=0$ | $\pi/2$ | $\dfrac{q}{2U}$ |
| far downstream | $\to0$ | $\dfrac{q}{U}$ |

> [!example] $q=100$ m²/s, $U=30$ m/s
> $t_{max}=\dfrac{100}{30}=\boxed{3.33\text{ m}}$, $\ t(x=0)=\dfrac{100}{60}=\boxed{1.67\text{ m}}$, and the nose is $\dfrac{100}{60\pi}=0.53$ m ahead of the source.

**Quick check on $t_{max}$:** far downstream everything moves at $U$, so all the source flow $q$ needs a height $q/U$ ✓.

Related: [[Elementary Flows]], [[Flow over a Cylinder]]
