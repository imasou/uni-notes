---
tags: [fluids, statics, method, exam]
week: 2
aliases: [ISA, International Standard Atmosphere, Altimeter, Lapse rate]
---
# Standard atmosphere and altimetry

Part of [[Fluid Statics MOC]] · [[Fluids Week 02 - Atmosphere and Bernoulli]] · L4

The International Standard Atmosphere (ISA) is an agreed model atmosphere used for calibrating altimeters and for aircraft calculations. It is treated as a fluid at rest.

| Quantity | Value |
|---|---|
| Sea-level pressure $P_{SL}$ | $1.01325\times10^5$ Pa |
| Sea-level temperature $T_{SL}$ | 288.15 K (15 °C) |
| Lapse rate $L$ | 6.5 K/km up to 11 km (troposphere) |
| Above 11 km (stratosphere) | constant 216.65 K (the slides round to 216.5 K) |

> [!key] Troposphere
> $$T=T_{SL}-Lz,\qquad \frac{P}{P_{SL}}=\left(1-\frac{Lz}{T_{SL}}\right)^{g/(LR)},\qquad \frac{g}{LR}=\frac{9.81}{0.0065\times287}=5.26$$

**Derivation:** put $\rho=p/(RT)$ and $T=T_{SL}-Lz$ into $dp/dz=-\rho g$, giving $\dfrac{dp}{p}=-\dfrac{g\,dz}{R(T_{SL}-Lz)}$, and integrate.

Inverted for altitude:
$$z=\frac{T_{SL}}{L}\left[1-\left(\frac{P}{P_{SL}}\right)^{LR/g}\right]$$

## How an altimeter goes wrong
An altimeter measures **pressure** and converts it to height with ISA values. If the real sea-level conditions differ, the reading is wrong.

1. Reading + ISA constants → actual pressure outside.
2. Actual pressure + actual $P_{SL},T_{SL}$ → true altitude.

> [!example] Altimeter reads 5000 m, but sea level is 101 500 Pa and 25 °C
> 1. $P=101\,325\left(1-\dfrac{0.0065\times5000}{288.15}\right)^{5.26}\approx5.40\times10^4$ Pa.
> 2. $z=\dfrac{298.15}{0.0065}\left[1-\left(\dfrac{5.40\times10^4}{101\,500}\right)^{1/5.26}\right]\approx\boxed{5186\text{ m}}$
>
> After landing at sea level the pressure is 101 500 Pa, so the altimeter shows $z\approx\boxed{-14.5\text{ m}}$.

**Altimeter settings:** QNH gives altitude above mean sea level, QFE gives height above the airfield, and QNE (standard setting, 1013.25 hPa) gives flight level.

> [!warning] Units
> $L$ must be in K/m (0.0065) when $z$ is in metres and $R$ is in J/(kg K).

Related: [[Hydrostatic Pressure]], [[Dynamic Similarity]] (flight conditions at altitude)
