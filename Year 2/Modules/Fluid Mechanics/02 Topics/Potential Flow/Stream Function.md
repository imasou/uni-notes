---
tags: [fluids, potential-flow, method, exam]
week: 3
aliases: [psi, Streamfunction]
---
# Stream function

Part of [[Potential Flow MOC]] · [[Fluids Week 03 - Momentum and Stream Function]] · L7

> [!key] Definition (2D incompressible flow)
> $$u=\frac{\partial\psi}{\partial y},\quad v=-\frac{\partial\psi}{\partial x}\qquad\text{polar: } v_r=\frac1r\frac{\partial\psi}{\partial\theta},\quad v_t=-\frac{\partial\psi}{\partial r}$$

- It satisfies [[Continuity Equation|continuity]] automatically, because $\frac{\partial^2\psi}{\partial x\partial y}-\frac{\partial^2\psi}{\partial y\partial x}=0$.
- $\psi$ is constant along a streamline.
- The volume flow rate per unit depth between two streamlines is $\lvert\psi_2-\psi_1\rvert$ (m²/s).

## Recipe
- **Given $\psi$:** differentiate for $u,v$, then $V=\sqrt{u^2+v^2}$ and $\theta=\tan^{-1}(v/u)$ in the correct quadrant.
- **Given $u,v$:** integrate $u$ with respect to $y$, then fix the unknown function of $x$ using $v$.
- **Sketch:** set $\psi=$ constant and draw the curves. Direction comes from the signs of $u,v$.

> [!example] $\psi=6x^2+5y$ at $(1,3)$
> $u=5$, $v=-12x=-12$. So $V=\boxed{13\text{ m/s}}$ at $\boxed{-67.4°}$ (below the $x$-axis).

> [!example] $\psi=6x+3y$
> $u=3$, $v=-6$: $V=6.71$ m/s at $-63.4°$. Streamlines are the straight lines $y=-2x+c$. Vorticity $\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}=0$, so the flow is irrotational.

> [!example] Flow between streamlines
> Uniform flow at 2 m/s with $\psi=2$ and $\psi=12$. The lines are at $y=1$ and $y=6$, so $\dot Q=2\times5=10$ m²/s $=\Delta\psi$ ✓.

Related: [[Velocity Potential]], [[Elementary Flows]]
