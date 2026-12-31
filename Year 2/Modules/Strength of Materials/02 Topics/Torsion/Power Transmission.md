---
tags: [som, torsion, method, exam]
week: 6
aliases: [Shaft power, Shaft design]
---
# Power transmission

Part of [[Torsion MOC]] · [[SoM Week 06 - Power, Shafts and Beam Diagrams]] · L15

> [!key]
> $$P=T\omega,\qquad\omega=\frac{2\pi N}{60},\qquad T=\frac{30P}{\pi N}$$
> $P$ in W, $T$ in N m, $N$ in rev/min.

Solid shaft for an allowable stress: $\quad d\ge\sqrt[3]{\dfrac{16T}{\pi\tau_{allow}}}$

For the same power, a **slower** shaft carries more torque and must be thicker, with $d\propto N^{-1/3}$. A wind turbine's main shaft turning 100 times slower than the generator needs a diameter about $\sqrt[3]{100}\approx4.6$ times larger.

> [!example] Ship's propeller shaft
> 200 kW at 300 rev/min, $\tau_{allow}=100$ MPa.
> $T=\dfrac{30\times200\,000}{300\pi}=6366$ N m, $\ d\ge\sqrt[3]{\dfrac{16\times6.366\times10^6}{100\pi}}=68.7$ mm. Choose $\boxed{70\text{ mm}}$.

> [!example] Minimum speed of a hollow shaft
> 42/30 mm, 90 kW, $\tau\le50$ MPa.
> $I_p=2.260\times10^5$ mm⁴, $T_{max}=\dfrac{50\times2.260\times10^5}{21}=538$ N m, $\ N=\dfrac{30\times90\,000}{538\pi}=\boxed{1597\text{ rev/min}}$.
> Slower than this needs more torque, so the stress would be too high.

Related: [[Torsion Shear Stress]]
