---
tags: [maths2, pdes, method]
week: 6
---
# Direct integration (PDEs)

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] (L18) · HELM 25.3

Works when the PDE involves derivatives with respect to **one** variable only (or can be integrated step by step). Integrate as for an ODE, but the "constants" of integration are **arbitrary functions of the other variable**.

## Examples
**$u_x = 2x+y$** ⇒ $u = x^2+xy+f(y)$.

**$u_{xy}=6xy^2$** ⇒ integrate in $y$: $u_x = 2xy^3+f(x)$ ⇒ integrate in $x$: $u = x^2y^3+F(x)+g(y)$, where $F'=f$.

**$u_{xx}=12x^2 t$ with $u(0,t)=0$, $u_x(0,t)=t^2$:**
$u_x = 4x^3t + f(t)$, $u_x(0,t)=t^2\Rightarrow f=t^2$.
$u = x^4t + xt^2 + g(t)$, $u(0,t)=0\Rightarrow g=0$. So $u=x^4t+xt^2$.

> [!tip]
> Check by differentiating back. Keep track of which variable each arbitrary function depends on.
