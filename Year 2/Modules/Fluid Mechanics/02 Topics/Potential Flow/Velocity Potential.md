---
tags: [fluids, potential-flow, definitions, exam]
week: 3
aliases: [phi, Potential flow]
---
# Velocity potential

Part of [[Potential Flow MOC]] · [[Fluids Week 03 - Momentum and Stream Function]] · L7

> [!key] Definition (irrotational flow only)
> $$u=\frac{\partial\phi}{\partial x},\quad v=\frac{\partial\phi}{\partial y}\qquad\text{polar: } v_r=\frac{\partial\phi}{\partial r},\quad v_t=\frac1r\frac{\partial\phi}{\partial\theta}$$

| | Stream function $\psi$ | Velocity potential $\phi$ |
|---|---|---|
| Automatically satisfies | continuity | irrotationality |
| Exists for | 2D incompressible flow | any irrotational flow |
| Constant along | streamlines | equipotential lines |

Streamlines and equipotential lines cross at right angles.

## Why superposition works
Put $\phi$ into continuity and $\psi$ into the irrotational condition:
$$\nabla^2\phi=0,\qquad\nabla^2\psi=0$$
Laplace's equation is **linear**, so the sum of two solutions is also a solution. Velocities add as vectors. Pressures do **not** add: find the total velocity first, then use [[Bernoulli's Equation]].

> [!example] Find $\phi$ for $u=2y,\ v=2x$
> $\partial\phi/\partial x=2y\Rightarrow\phi=2xy+f(y)$. Then $\partial\phi/\partial y=2x+f'(y)=2x\Rightarrow f=$ const. So $\phi=2xy$. Similarly $\psi=y^2-x^2$.

Related: [[Stream Function]], [[Elementary Flows]], [[Laplace's Equation]] (Mathematics 2)
