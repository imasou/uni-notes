---
tags: [fluids, compressible, exam]
week: 11
aliases: [Choked flow, Area-velocity relation, Convergent-divergent nozzle, de Laval nozzle]
---
# Nozzles and choked flow

Part of [[Compressible Flow MOC]] · [[Fluids Week 11 - Isentropic Flow and Nozzles]] · L22

> [!key] Area–velocity relation
> $$\frac{dA}A=(M^2-1)\frac{dV}V$$

| | Converging, $dA<0$ | Diverging, $dA>0$ |
|---|---|---|
| Subsonic, $M<1$ | speeds up | slows down |
| Supersonic, $M>1$ | slows down | speeds up |

At $M=1$, $dA=0$, so sonic flow can only occur at a minimum area, the **throat**.

**Derivation:** combine $\dfrac{dA}A=-\dfrac{dV}V-\dfrac{d\rho}\rho$ with Euler ($dp=-\rho V\,dV$) and $a^2=dp/d\rho$.

## Choking
- A converging nozzle can only accelerate subsonic flow up to $M=1$.
- Once the throat is sonic, lowering the downstream pressure cannot increase the mass flow. The nozzle is **choked**.
- For a given nozzle the mass flow then changes only with the upstream stagnation conditions.

## Converging–diverging nozzle, as exit pressure falls
1. Small pressure drop: subsonic all the way, fastest at the throat.
2. The throat reaches $M=1$: choked. The flow downstream is still subsonic.
3. Lower: supersonic after the throat, then a **normal shock** in the diverging part, and a subsonic exit.
4. The shock moves to the exit plane, then becomes **oblique shocks** outside the nozzle.
5. **Optimum:** exit pressure equals the surroundings, with no shock.
6. Lower still: **expansion waves** outside the exit.

> [!question] Where does a converging–diverging nozzle choke?
> At the throat, because it is the minimum area and the only place $M=1$ can occur in isentropic flow.

Related: [[Isentropic Relations]], [[Compressible Flow Basics]]
