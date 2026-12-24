---
tags: [moc, probability, maths2-y2]
---
# Probability — map of content

← [[00 Mathematics 2 Home]] · Weeks: [[Maths 2 Week 07 - Probability]] · [[Maths 2 Week 08 - Random Variables]] · [[Maths 2 Week 09 - Normal Distribution and CLT]]
Decks: [[ProbPP1 (3).pdf]] (basic) · [[ProbPP2.pdf]] (Binomial, Poisson) · [[ProbPP3 (2).pdf]] (continuous, Exponential) · [[ProbPP4.pdf]] (Normal)

## Rules
- [[Probability Rules]]
- [[Conditional Probability and Bayes' Theorem]]
- [[System Reliability]]
- [[Combinatorics]]

## Random variables
- [[Discrete Random Variables]] · [[Expectation and Variance]]
- [[Binomial Distribution]] · [[Poisson Distribution]]
- [[Continuous Random Variables]] · [[Uniform Distribution]] · [[Exponential Distribution]] · [[Normal Distribution]]
- [[Central Limit Theorem and Normal Approximations]]

## Which distribution?
```mermaid
flowchart TD
  Q{What is random?} -->|"number of successes in n fixed trials"| B["Binomial B(n,p)"]
  Q -->|"number of random events in an interval"| P["Poisson(λ)"]
  Q -->|"time until / between random events"| E["Exponential(v)"]
  Q -->|"sum or average of many things, measurement error"| N["Normal N(μ,σ²)"]
  Q -->|"equally likely over a range"| U["Uniform U(a,b)"]
  B -->|"n large, p small"| P
  B -->|"n large, np not extreme"| N
  P -->|"λ > 7"| N
```

## Summary table
| Distribution | $P(X=k)$ or $f(x)$ | Mean | Variance |
|---|---|---|---|
| $B(n,p)$ | $\binom nk p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| Poisson $\lambda$ | $\dfrac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ |
| $U(a,b)$ | $\dfrac{1}{b-a}$ | $\dfrac{a+b}2$ | $\dfrac{(b-a)^2}{12}$ |
| Exponential $v$ | $ve^{-vx}$, $x>0$ | $\dfrac1v$ | $\dfrac1{v^2}$ |
| $N(\mu,\sigma^2)$ | $\dfrac1{\sqrt{2\pi\sigma^2}}e^{-(x-\mu)^2/2\sigma^2}$ | $\mu$ | $\sigma^2$ |
