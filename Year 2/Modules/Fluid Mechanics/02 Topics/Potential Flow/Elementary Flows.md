---
tags: [fluids, potential-flow, exam]
week: 4
aliases: [Source, Sink, Doublet, Point vortex, Uniform flow]
---
# Elementary flows

Part of [[Potential Flow MOC]] · [[Fluids Week 04 - Elementary Flows]] · L8

| Flow | Velocity | $\psi$ | $\phi$ |
|---|---|---|---|
| Uniform (along $x$) | $u=U,\ v=0$ | $Uy=Ur\sin\theta$ | $Ux=Ur\cos\theta$ |
| Source, strength $q$ | $v_r=\dfrac{q}{2\pi r},\ v_t=0$ | $\dfrac{q}{2\pi}\theta$ | $\dfrac{q}{2\pi}\ln\dfrac{r}{r_0}$ |
| Sink | $v_r=-\dfrac{q}{2\pi r},\ v_t=0$ | $-\dfrac{q}{2\pi}\theta$ | $-\dfrac{q}{2\pi}\ln\dfrac{r}{r_0}$ |
| Point vortex | $v_r=0,\ v_t=\dfrac{\Gamma}{2\pi r}$ | $-\dfrac{\Gamma}{2\pi}\ln\dfrac{r}{r_0}$ | $\dfrac{\Gamma}{2\pi}\theta$ |
| Doublet, strength $C$ | from $\psi$ | $-\dfrac{C\sin\theta}{2\pi r}$ | $\dfrac{C\cos\theta}{2\pi r}$ |

- **Source/sink:** streamlines are radial, equipotentials are circles. $q$ is the volume flow per unit depth (m²/s).
- **Vortex:** the reverse. Streamlines are circles, equipotentials are radial. $\Gamma>0$ is anticlockwise.
- **Doublet:** a source at $(-b,0)$ and a sink at $(b,0)$ brought together with $2bq=C$ held constant.

> [!tip] Remember one, derive the rest
> For a source, all the flow $q$ crosses a circle of circumference $2\pi r$, so $v_r=q/(2\pi r)$. For a vortex, $\Gamma=2\pi r\,v_t$. Then integrate for $\psi$ and $\phi$.

Combinations: [[Semi-Infinite Body]], [[Flow over a Cylinder]], [[Spinning Cylinder and Lift]]
