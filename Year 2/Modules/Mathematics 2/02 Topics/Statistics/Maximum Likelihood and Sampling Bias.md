---
tags: [maths2, statistics, theory]
week: 9
aliases: [MLE, Estimators, Unbiased estimator, Bias]
---
# Maximum likelihood and sampling bias

Part of [[Statistics MOC]] · [[Maths 2 Week 09 - Normal Distribution and CLT]] (L27)

## Estimators
Estimate a population parameter $\theta$ (e.g. $\mu$) from data $D$. An estimator $\hat\theta$ is:
- **unbiased** if on average (over possible samples) it equals the truth: bias $b=E[\hat\theta]-\theta=0$;
- **efficient** if its spread $\operatorname{Var}(\hat\theta)$ is small.

## Maximum likelihood
The value of $\theta$ maximising the likelihood $P(D\mid\theta)$ is the **maximum likelihood estimate**: it makes the observed data most likely. With a flat prior it's also the most probable value given the data ([[Conditional Probability and Bayes' Theorem|Bayes]]).

**Normal mean**: for $X_i\sim N(\mu,\sigma^2)$, maximising $\prod e^{-(X_i-\mu)^2/2\sigma^2}$ = minimising $\sum(X_i-\mu)^2$ ⇒ $\hat\mu=\bar X$. And $E[\bar X]=\mu$: **unbiased**.

**Normal variance**: ML gives $\hat\sigma^2=\tfrac1n\sum(X_i-\bar X)^2$ — **biased** low, $E[\hat\sigma^2]=\tfrac{n-1}{n}\sigma^2$ (for $n=3$, two-thirds). Because $\bar X$ sits closer to the data than the true $\mu$ does:
$$\sum(X_i-\mu)^2=\sum(X_i-\bar X)^2+n(\bar X-\mu)^2.$$
Hence use the unbiased $s^2=\dfrac1{n-1}\sum(X_i-\bar X)^2$.

**Lecture example** ($\mu=0,\sigma=1$ unknown to us; data $0.8622, 0.3188, -1.3077$):
$\bar X=-0.0422$; $\hat\sigma^2=2.5497/3=0.850$; using true mean $2.5551/3=0.852$; unbiased $s^2=2.5497/2=1.275$.

## Sampling bias
Estimating the mean IQ of UK adults — which is closest to unbiased?
1. 100 random university students — **biased** (not a cross-section of adults)
2. First two adults who answer random phone calls — **unbiased** (but very noisy)
3. Volunteers answering a newspaper advert — **biased** (self-selection)

> [!warning]
> A large sample doesn't cure bias: 100 students give a precise estimate of the wrong quantity.
