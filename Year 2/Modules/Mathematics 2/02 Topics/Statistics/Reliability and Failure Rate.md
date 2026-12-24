---
tags: [maths2, statistics, reliability, exam]
week: 11
aliases: [Reliability function, Failure rate, Hazard rate, MTTF, Censored data, Accelerated life testing]
---
# Reliability and failure rate

Part of [[Statistics MOC]] · [[Maths 2 Week 11 - Reliability and Exam Prep]] (L31) · deck [[ProbPP8 (4).pdf]] · builds on [[Exponential Distribution]] and [[System Reliability]]

$T$ = time to failure with pdf $f(t)$, cdf $F(t)$.

| Quantity | Definition |
|---|---|
| Reliability | $R(t)=P(T>t)=1-F(t)=\int_t^\infty f(x)\,dx$ |
| Failure (hazard) rate | $\phi(t)=\dfrac{f(t)}{R(t)}$ — failure rate among survivors at $t$ |
| Mean time to failure | $E[T]=\int_0^\infty t f(t)\,dt$ |

## Exponential ⇒ constant failure rate
$f=ve^{-vt}$, $R=\int_t^\infty ve^{-vx}dx=e^{-vt}$, so $\phi(t)=v$ — constant, no ageing (memoryless). MTTF $=1/v$.

Real components: **bathtub curve** — decreasing $\phi$ (infant mortality / burn-in), constant (random failures), increasing (wear-out).

## Accelerated life testing
Long-lived products: test under harsher conditions (heat, voltage, load) to get failures quickly, then extrapolate.

## Censored data (constant rate)
Not all items fail during the test. With constant rate:
$$\hat v=\frac{\text{number of failures}}{\text{total time on test}},\qquad \text{MTTF}=\frac1{\hat v}.$$

**Example**: 50 components tested for 2 weeks; 20 fail, average failure time 1.2 weeks.
Total time $=20(1.2)+30(2)=84$ component-weeks. $\hat v=20/84$ ⇒ **MTTF $=4.2$ weeks**.
(Averaging only the failures, 1.2 weeks, badly underestimates — the survivors' time counts.)

## Worked: power-law lifetime (note 11 Dec)
$f(t)=kt^{-3}$ for $t\ge1$. Then $k=2$, $E[T]=2$, $R(t)=t^{-2}$, $\phi(t)=\dfrac{2t^{-3}}{t^{-2}}=\dfrac2t$ — **decreasing** failure rate (components that survive early on get more reliable). Full solution: [[Maths 2 Problem Set 2 - Worked Solutions#Another Problem 5 (note 11 Dec)]].
