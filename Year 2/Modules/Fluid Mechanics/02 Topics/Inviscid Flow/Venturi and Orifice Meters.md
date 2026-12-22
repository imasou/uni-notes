---
tags: [fluids, measurement, method, exam]
week: 5
aliases: [Venturi meter, Orifice plate, Discharge coefficient]
---
# Venturi and orifice meters

Part of [[Inviscid Flow MOC]] · [[Fluids Week 05 - Lift and Flow Measurement]] · L11

> [!key] Flow rate from a pressure drop (horizontal pipe)
> $$U_1=\sqrt{\frac{\dfrac2\rho(p_1-p_2)}{\left(\dfrac{A_1}{A_2}\right)^2-1}},\qquad \dot Q_{ideal}=U_1A_1,\qquad \dot Q_{actual}=C_d\,\dot Q_{ideal}$$

**Derivation:** Bernoulli between pipe (1) and throat (2), then replace $U_2$ with $U_1A_1/A_2$. If the pipe slopes, use $p+\rho gz$ instead of $p$. With a manometer, $p_1-p_2=\rho_mg\,\Delta h$ for a gas.

| Meter | Typical $C_d$ | Why |
|---|---|---|
| Venturi | 0.98 | smooth contraction and gentle diffuser, little loss |
| Orifice plate | 0.60–0.65 | flow separates at the sharp edge, and the jet narrows further downstream (vena contracta) so its real area is smaller than $A_2$ |

The orifice plate is cheap and short but wastes more pressure.

> [!example] Orifice plate on an air pipe
> Air at $10^5$ Pa and 20 °C, pipe 0.25 m, orifice 0.15 m, $\Delta p=500$ Pa, $C_d=0.65$.
> - $\rho=1.189$ kg/m³, $A_1/A_2=(0.25/0.15)^2=2.778$
> - $U_1=\sqrt{\dfrac{2\times500/1.189}{2.778^2-1}}=11.19$ m/s
> - $\dot Q=0.65\times11.19\times0.0491=\boxed{0.357\text{ m}^3/\text{s}}$ and $\dot m=0.424$ kg/s
> - Far downstream $p=9.5\times10^4$ Pa at the same temperature, so $\rho=1.129$ and $\bar U=\dfrac{\dot m}{\rho A_1}=\boxed{7.66\text{ m/s}}$
>
> The tutorial sheet quotes 0.36 m³/s and 7.68 m/s. The difference is rounding.

> [!warning]
> $\Delta p$ alone fixes the ideal flow. $C_d$ multiplies the flow **rate**, not the pressure.

Related: [[Bernoulli's Equation]], [[Continuity Equation]], [[Flow Separation]]
