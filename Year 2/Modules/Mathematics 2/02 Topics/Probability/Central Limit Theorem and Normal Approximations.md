---
tags: [maths2, probability, theorem, exam]
week: 9
aliases: [CLT, Continuity correction, Normal approximation]
---
# Central limit theorem and Normal approximations

Part of [[Probability MOC]] · [[Maths 2 Week 09 - Normal Distribution and CLT]] (L26)

> [!key] Central limit theorem
> If $X_1,X_2,\dots$ are independent with the same distribution, mean $\mu$, variance $\sigma^2$ (finite), then
> $$\sum_{i=1}^n X_i \to N(n\mu,\ n\sigma^2),\qquad \bar X_n=\frac1n\sum X_i \approx N\!\left(\mu,\ \frac{\sigma^2}{n}\right).$$
> Whatever the original distribution! Basis of [[Confidence Intervals]].

**London Eye** (800 people, $\mu=72.4$, $\sigma=15$ kg): total $\sim N(57\,920,\ 180\,000)$, SD ≈ 424 kg.

## Normal approximation to the Binomial
$X\sim B(n,p)$, $n$ large, $np$ not too near $0$ or $n$:
$$X\approx N\big(np,\ np(1-p)\big)$$
Use a **continuity correction** (discrete integer $k$ ↔ interval $[k-0.5,\,k+0.5]$):
| Binomial | Normal |
|---|---|
| $P(X\le6)$ | $P(Y<6.5)$ |
| $P(X\ge3)$ | $P(Y>2.5)$ |
| $P(X=4)$ | $P(3.5<Y<4.5)$ |

**Coin, $n=10$**: $\mu=5$, $\sigma^2=2.5$. $P(X\le6)$ exact $0.8281$; approx $\Phi\!\left(\tfrac{1.5}{\sqrt{2.5}}\right)=\Phi(0.9487)=0.8286$.

## Normal approximation to the Poisson
$Y\sim\text{Po}(\lambda)$, $\lambda$ large ($>7$): $Y\approx N(\lambda,\lambda)$. Again use the continuity correction.

**Stock control**: $\lambda=20$, want $P(\text{run out})<0.005$ → order **32** pills (see [[Poisson Distribution]]).

## Approximations at a glance
```mermaid
flowchart LR
  B["B(n,p)"] -->|"n large, p small, np < 7"| P["Po(np)"]
  B -->|"n large, np(1-p) moderate"| N1["N(np, np(1-p))"]
  P -->|"λ > 7"| N2["N(λ, λ)"]
```
