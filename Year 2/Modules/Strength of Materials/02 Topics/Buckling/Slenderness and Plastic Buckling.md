---
tags: [som, buckling, method, exam]
week: 9
aliases: [Slenderness ratio, Critical stress, Intermediate column]
---
# Slenderness and plastic buckling

Part of [[Buckling MOC]] · [[SoM Week 09 - Buckling Design]] · L28

> [!key]
> $$r_g=\sqrt{\frac IA},\qquad\lambda=\frac{\ell_b}{r_g},\qquad\sigma_{cr}=\frac{P_{cr}}A=\frac{\pi^2E}{\lambda^2},\qquad\lambda_0=\pi\sqrt{\frac E{\sigma_p}}$$
> Euler is valid only for $\lambda\ge\lambda_0$, because Hooke's law must still hold at $\sigma_{cr}$.

| Range | Column | Critical stress |
|---|---|---|
| $\lambda\ge\lambda_0$ | slender | $\pi^2E/\lambda^2$ |
| $\lambda_1<\lambda<\lambda_0$ | intermediate | $a-b\lambda$ |
| $\lambda\le\lambda_1$ | short | $\sigma_Y$, yields first |

For structural steel ($\sigma_p\approx200$ MPa) $\lambda_0\approx100$. $a$ and $b$ are material constants and will be given.

$r_g$: solid circle $d/4$, rectangle (weak axis) $b/\sqrt{12}$.

> [!warning] Always check $\lambda$ after using Euler
> For an intermediate column, Euler gives a critical load that is **too high**, which is unsafe.

> [!example] The guyed post again
> 40/30 mm tube: $r_g=12.5$ mm, $\ \ell_b=2100/\sqrt2=1485$ mm, $\ \lambda=\boxed{118.8}$. With $E=206$ GPa, $\lambda_0=\boxed{100.8}$. $\lambda>\lambda_0$, so Euler was valid ✓.

> [!example] Roof strut: Euler not valid
> 56/48 mm pinned tube, 1.5 m, $E=200$ GPa. Two cables at 70° to the strut each pull with $F$.
> $P_{cr}=194.9$ kN and $2F\cos70°=P_{cr}$, so $F=\boxed{285\text{ kN}}$.
> But $\lambda=81.3<100$, and $\sigma_{cr}=298$ MPa is above $\sigma_p$. For structural steel 285 kN is only an upper bound. With $a=460$, $b=2.57$ MPa the load would be about 240 kN.

Related: [[Buckling Design]], [[Area Properties]]
