---
tags: [maths2, probability, distribution, exam]
week: 7
aliases: ["B(n,p)", Binomial]
---
# Binomial distribution

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L21) · [[Maths 2 Week 08 - Random Variables]] (L22) · deck [[ProbPP2.pdf]]

$X\sim B(n,p)$: number of successes in $n$ **independent** trials, each with the **same** success probability $p$.
$$P(X=k)=\binom nk p^k(1-p)^{n-k},\qquad k=0,1,\dots,n$$

**Why**: any particular sequence with $k$ successes has probability $p^k(1-p)^{n-k}$, and there are $\binom nk$ such sequences ([[Combinatorics]]).

## Mean and variance
$$E[X]=np,\qquad \operatorname{Var}(X)=np(1-p)$$
Derivation: $X=\sum_{i=1}^n X_i$ with Bernoulli $X_i$: $E[X_i]=p$, $\operatorname{Var}(X_i)=p-p^2$; means add and (independent) variances add — see [[Expectation and Variance]].

## Where it occurs
- Quality control: $n$ items sampled, $X$ = number satisfactory/defective → [[Acceptance Sampling]]
- Surveys: $X$ = number preferring product A
- Telecoms: $X$ = messages with invalid address
- $X$ = number of items above a threshold

## Approximations
- $n$ large, $p$ small ($np\lesssim7$): $X\approx\text{Poisson}(np)$ → [[Poisson Distribution]]
- $n$ large, $np$ not near 0 or $n$: $X\approx N(np,\,np(1-p))$ with continuity correction → [[Central Limit Theorem and Normal Approximations]]

## Example
$X\sim B(10,0.5)$: $P(X\le6)=\sum_{k=0}^6\binom{10}k0.5^{10}=0.8281$.
