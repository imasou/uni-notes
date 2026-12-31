---
tags: [maths2, probability, distribution, exam]
week: 8
aliases: [Gaussian, "N(μ,σ²)", Standard normal, Z-score]
---
# Normal distribution

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L24) · [[Maths 2 Week 09 - Normal Distribution and CLT]] (L25) · deck [[ProbPP4.pdf]] · table [[Normal_Tables.pdf]]

$$f(x)=\frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),\quad -\infty<x<\infty$$
$X\sim N(\mu,\sigma^2)$ — mean $\mu$, **variance** $\sigma^2$ (careful: the second parameter is the variance).

No closed-form integral → **standardise** and use tables:
$$Z=\frac{X-\mu}{\sigma}\sim N(0,1),\qquad f(z)=\frac1{\sqrt{2\pi}}e^{-z^2/2}.$$

## Key values
| Two-sided | $P(\lvert Z\rvert<z)$ | $z$ |
|---|---|---|
| 90% | 0.90 | 1.645 |
| 95% | 0.95 | 1.96 |
| 99% | 0.99 | 2.576 |

So $X\in\mu\pm1.96\sigma$ with probability 0.95 (≈ "within 2 SDs").

## Symmetry tricks
$P(Z<-a)=P(Z>a)=1-P(Z<a)$. Which is **not** equal to $P(Z<0.7)$? → $1-P(Z>-0.7)=P(Z<-0.7)$.

## Worked examples
**Thermometer** $Z\sim N(0,1)$: $P(\text{too cold by}>1.54)=P(Z<-1.54)=0.0618$.

**Copper pipe** $X\sim N(15.00,\,0.02^2)$, fitting $Y\sim N(15.07,\,0.022^2)$:
1. $P(X>14.99)=P(Z>-0.5)=0.6915$.
2. 95% range: $15\pm1.96(0.02)$ ⇒ $14.961<X<15.039$ mm. Hence $P(X>15.039)=0.025$.
3. Fits if $X<Y$: $Y-X\sim N(0.07,\ 0.02^2+0.022^2)=N(0.07,\ 0.000884)$, SD $0.0297$.
$P(Y-X>0)=P\!\left(Z>\dfrac{-0.07}{0.0297}\right)=P(Z>-2.35)\approx0.991$.

**To make a fit more likely**: decrease the variance of $X$ (or $Y$), or increase the mean gap.

## Linear combinations
For independent $X_i\sim N(\mu_i,\sigma_i^2)$:
$$\sum c_iX_i\sim N\!\left(\sum c_i\mu_i,\ \sum c_i^2\sigma_i^2\right)$$
— sums of Normals are Normal. Next: [[Central Limit Theorem and Normal Approximations]].
