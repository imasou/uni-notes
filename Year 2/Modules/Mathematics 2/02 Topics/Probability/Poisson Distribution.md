---
tags: [maths2, probability, distribution, exam]
week: 8
aliases: [Poisson, Poisson process]
---
# Poisson distribution

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L22–L24) · deck [[ProbPP2.pdf]] · Exam Problem 4

Number of **independent, randomly occurring** events in a fixed interval, with mean number $\lambda$:
$$P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!},\qquad k=0,1,2,\dots$$
$$E[X]=\operatorname{Var}(X)=\lambda$$

- **Sum** of independent Poissons is Poisson with mean $\sum\lambda_i$.
- **Poisson process** with rate $v$: count in time $t$ is Poisson with $\lambda=vt$.
- **Approximation to Binomial**: $B(n,p)\approx\text{Po}(np)$ for large $n$, small $p$ ($np\lesssim7$).
- For $\lambda>7$: $\approx N(\lambda,\lambda)$ → [[Central Limit Theorem and Normal Approximations]].
- Time to first / between events → [[Exponential Distribution]].

## Poisson or not?
| Situation | Poisson? | Why |
|---|---|---|
| Duds found testing 4 components | ✗ | Binomial (fixed $n=4$) |
| Heart attacks in Brighton per year | ✓ | many people, independent, rare |
| Planes landing at Heathrow 8–9am | ✗ | scheduled, spaced deliberately |
| Punctures on the M1 per year | ✓ (mostly) | but broken glass in one lane → not independent |
| People flooded out in July | ✗ | each flood hits many homes at once |
| Trains arriving at Falmer per hour | ✗ | timetabled |
| Lottery winners living in Brighton per year | ✓ | random events in a fixed interval |
| Days between solar eclipses | ✗ | not random; and a time, not a count |
| Days until a component fails | ✗ | a time → Exponential |

## Worked examples
**Parts failing** — $p=10^{-6}$, $n=5\times10^6$ ⇒ $\lambda=5$.
$P(X\ge3)=1-e^{-5}\left(1+5+\tfrac{25}2\right)=1-18.5e^{-5}\approx0.875$.

**Data packets** (exam Problem 4) — rate 2/min, $N_t\sim\text{Po}(2t)$:
- $P(N_3=4)=e^{-6}6^4/4!=54e^{-6}\approx0.134$
- $P(N_1\ge1)=1-e^{-2}\approx0.865$
- Max switch-off time with $P(\text{miss}\ge1)\le0.05$: $e^{-2t}\ge0.95 \Rightarrow t\le\tfrac{-\ln0.95}{2}=0.0256$ min $\approx1.54$ s.

**Hospital stock control** — virus patients every 5 days on average; 100-day order ⇒ $\lambda=20$. Order $n$ pills so $P(X>n)<0.005$: Normal approx $N(20,20)$ with continuity correction, $\dfrac{n+0.5-20}{\sqrt{20}}>2.576 \Rightarrow n\ge32$ (exact Poisson also gives 32).
