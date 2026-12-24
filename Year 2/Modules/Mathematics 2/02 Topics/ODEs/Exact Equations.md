---
tags: [maths2, odes, first-order, method]
week: 1
---
# Exact equations

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]]

## Form 1: product rule in disguise
> [!key] Key point
> $$f(x)\frac{dy}{dx}+f'(x)\,y = g(x) \iff \frac{d}{dx}\big(f(x)\,y\big)=g(x) \Rightarrow f(x)\,y = \int g(x)\,dx.$$

**Example.** $x y' + y = 3x^2$ is $\frac{d}{dx}(xy) = 3x^2$, so $xy = x^3 + C$, $y = x^2 + \dfrac{C}{x}$.

**Example.** $x^3 y' + 3x^2 y = x$: coefficient of $y$ is the derivative of $x^3$, so $\frac{d}{dx}(x^3y)=x$, $x^3 y = \tfrac{x^2}{2}+C$, $y = \dfrac{1}{2x}+\dfrac{C}{x^3}$.

> [!note] Structure of the solution
> $y = x^2 + C/x$ = particular part $x^2$ + "indefinite" part $C/x$. The indefinite part $y_i = C/x$ solves the **homogeneous** equation $xy'+y=0$ — same structure as [[Second-Order Linear ODEs|$y_{cf}+y_p$]].

If the equation is **not** exact (e.g. $x^2y'+3xy=x^3$), multiply by an [[Integrating Factor]] to make it exact.

## Form 2: $M(x,y) + N(x,y)\,y' = 0$
**Definition.** Exact if there is $\psi(x,y)$ with $\dfrac{\partial\psi}{\partial x}=M$, $\dfrac{\partial\psi}{\partial y}=N$. Then the ODE says $\frac{d}{dx}\psi(x,y(x)) = 0$, so the solution is $\psi(x,y)=C$.

**Criterion** (in a simply connected region):
$$\frac{\partial M}{\partial y} = \frac{\partial N}{\partial x}.$$

### Worked example — $3x^2 - 2y^2 + (1-4xy)\,y' = 0$
- $M = 3x^2-2y^2 \Rightarrow M_y = -4y$; $N = 1-4xy \Rightarrow N_x = -4y$. ✓ exact.
- $\psi_x = 3x^2-2y^2 \Rightarrow \psi = x^3 - 2xy^2 + h(y)$.
- $\psi_y = -4xy + h'(y) = 1-4xy \Rightarrow h'(y)=1,\ h=y$.
- Solution: $\boxed{x^3 - 2xy^2 + y = C}$.
