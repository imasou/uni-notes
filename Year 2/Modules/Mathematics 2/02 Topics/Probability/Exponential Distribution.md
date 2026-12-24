---
tags: [maths2, probability, distribution, reliability, exam]
week: 8
aliases: [Exponential, Memoryless]
---
# Exponential distribution

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L23–L24) · deck [[ProbPP3 (2).pdf]] · reliability use: [[Reliability and Failure Rate]]

Time until / between events of a **Poisson process** with constant rate $v$:
$$f(y)=\begin{cases}ve^{-vy}&y>0\\0&y<0\end{cases},\qquad F(y)=1-e^{-vy},\qquad P(Y>y)=e^{-vy}$$
$$E[Y]=\frac1v,\qquad \operatorname{Var}(Y)=\frac1{v^2}\ (\sigma=\mu)$$

## Link to Poisson
In time $t$ the count is Poisson with $\lambda=vt$, so
$$P(\text{no events in }t)=\frac{e^{-\lambda}\lambda^0}{0!}=e^{-vt}=P(T>t).$$
Differentiating $F(t)=1-e^{-vt}$ gives $f(t)=ve^{-vt}$.

| Poisson | Exponential |
|---|---|
| discrete | continuous |
| $P(\text{number of events})$ | $P(\text{time until first event})$ |

## Memoryless
$P(T>s+t\mid T>s)=P(T>t)$: an old component is as good as new. So a used component that's survived 5 years should fail at the same rate as a new one.

**Lecture question**: 50% of new components last >5 yr but only 30% of used ones. Exponential? **No** — the failure rate must increase with age (wear-out).

## Worked examples
**Lightning** — 3 UK deaths/yr ⇒ $v=3$/yr.
$P(\text{next death within 1 yr})=\int_0^1 3e^{-3t}dt=1-e^{-3}\approx0.95$.

**Component reliability** — 10% failed by 1000 h.
$e^{-1000v}=0.9 \Rightarrow v=\tfrac{-\ln0.9}{1000}=1.054\times10^{-4}\ \mathrm{h^{-1}}$.
(a) $P(Y>5000)=e^{-5000v}=0.9^5\approx0.590$.
(b) Mean = SD = $1/v\approx9491$ h.

**Which is exponential?** Time until a new car's engine leaks — no (wear); punctures in a lifetime — a count (Poisson); working life of a new hard disk — no (wear-out). Answer: none.
