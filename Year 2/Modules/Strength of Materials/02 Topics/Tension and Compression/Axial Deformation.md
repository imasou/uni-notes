---
tags: [som, axial, method, exam]
week: 3
aliases: [Axial force diagram, Bar elongation, Self-weight]
---
# Axial deformation

Part of [[Tension and Compression MOC]] · [[SoM Week 03 - Strain Gauges and Axial Bars]] · L8

> [!key] Elongation
> $$\sigma=\frac NA,\qquad\delta=\frac{N\ell}{EA}\ \text{(uniform)},\qquad\delta=\sum_i\frac{N_i\ell_i}{E_iA_i},\qquad\delta=\int_0^\ell\frac{N(x)}{EA(x)}\,dx$$

Valid in the elastic range and away from points of load (Saint-Venant's principle: local effects fade within about one width).

## Recipe
1. Cut each region. Draw $N$ as **tension**.
2. Plot the axial force diagram. It jumps at each point load.
3. $\sigma_i=N_i/A_i$. Check the largest magnitude.
4. Add the **signed** elongations.

## Worked example: stepped load
Steel bar ABCDE, $A=500$ mm², $E=200$ GPa, fixed at A. Loads directed away from A: 30 kN at D and 20 kN at the free end E. Loads directed towards A: 40 kN at C and 60 kN at B. Working from the free end:

| Segment | $N$ (kN) | $\sigma$ (MPa) | $\ell$ (mm) |
|---|---|---|---|
| AB | −50 | −100 | 300 |
| BC | 10 | 20 | 200 |
| CD | 50 | 100 | 200 |
| DE | 20 | 40 | 400 |

$$\delta=\frac{(-50\times300+10\times200+50\times200+20\times400)\times10^3}{200\,000\times500}=\boxed{+0.05\text{ mm}}$$
With $\sigma_Y=250$ MPa the factor of safety is $250/100=2.5$.

## Self-weight
A hanging bar with end load $P$ and specific weight $\gamma=\rho g$, measured from the free end:
$$\sigma(x)=\frac PA+\gamma x,\qquad\delta=\frac{P\ell}{EA}+\frac{\gamma\ell^2}{2E}$$
The longest rod that can hang under its own weight is $\ell_{cr}=\dfrac{\sigma_{allow}}{\rho g}$, whatever its area. For steel at 125 MPa that is about 1620 m.

**Bar of equal strength:** $A(x)=A_0e^{\gamma x/\sigma}$ keeps the stress constant along the length.

**Strain energy:** $U=\dfrac{N^2\ell}{2EA}$, and per unit volume $u=\dfrac{\sigma^2}{2E}$.

Related: [[Statically Indeterminate Bars]], [[Thermal Stress]], [[Impact Loading]]
