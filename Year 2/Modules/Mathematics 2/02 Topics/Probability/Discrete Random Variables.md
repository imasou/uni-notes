---
tags: [maths2, probability, definitions]
week: 7
aliases: [Random variable, Probability mass function]
---
# Discrete random variables

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L21)

A **random variable** $X$ is a numerical quantity whose value depends on chance. **Discrete** = takes countable values ($0,1,2,\dots$).

Described by its probability distribution $P(X=k)$ with
$$P(X=k)\ge0,\qquad \sum_k P(X=k)=1.$$

## Mean (expected value)
$$\mu = E[X] = \langle X\rangle = \sum_k k\,P(X=k)$$
More generally $E[f(X)]=\sum_k f(k)P(X=k)$.

Example — fair die: $E[X]=\tfrac16(1+2+\dots+6)=3.5$.

Variance etc.: [[Expectation and Variance]].

## Bernoulli trial
One trial with two outcomes, "success" ($p$) / "failure" ($1-p$): coin toss, satisfactory/unsatisfactory item, agree/disagree. $n$ independent Bernoulli trials → [[Binomial Distribution]].
