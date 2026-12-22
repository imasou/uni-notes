---
tags: [fluids, compressible, method, exam]
week: 10
aliases: [Speed of sound, Mach number, Mach cone, Mach angle]
---
# Speed of sound and Mach cone

Part of [[Compressible Flow MOC]] · [[Fluids Week 10 - Compressible Flow]] · L21

> [!key] Results
> $$a=\sqrt{\frac{dp}{d\rho}}=\sqrt{\frac{\gamma p}\rho}=\sqrt{\gamma RT},\qquad M=\frac Va,\qquad\theta=\sin^{-1}\frac1M$$
> $\theta$ is the **half** angle of the cone.

## Derivation of $a$
A piston moving at a small speed $v$ in a tube sends a weak pressure wave ahead at speed $a$.
1. Mass: $\rho v=a\,d\rho$ (dropping $v\,d\rho$).
2. Momentum: $dp=\rho av$.
3. Eliminate $v$: $a^2=\dfrac{dp}{d\rho}$.
4. Sound is adiabatic, $p=k\rho^\gamma$, so $\dfrac{dp}{d\rho}=\dfrac{\gamma p}\rho=\gamma RT$.

The speed depends only on temperature for a given gas.

## Mach cone
In time $t$ a source moves $Vt$ and its sound travels $at$. For $V>a$ the waves pile up on a cone with $\sin\theta=at/Vt=1/M$. An observer outside the cone hears nothing. For $M<1$ no cone forms.

> [!example] Cone angle 30°, air at 5 °C
> $M=\dfrac1{\sin30°}=2$, $\ a=\sqrt{1.4\times287\times278.15}=334.3$ m/s, so $V=\boxed{669\text{ m/s}}$ ✓.

Related: [[Isentropic Relations]], [[Flow Lines and Flow Types]] (Mach regimes)
