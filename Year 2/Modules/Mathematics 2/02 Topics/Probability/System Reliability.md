---
tags: [maths2, probability, reliability, application]
week: 7
aliases: [Series and parallel systems, Bottom-up analysis]
---
# System reliability (bottom-up analysis)

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L20) · continues in [[Reliability and Failure Rate]]

Component $i$ works with probability $R_i$ (its reliability), independently.

## Series — all must work
$$R_{\text{series}} = R_1R_2\cdots R_n$$
Always less reliable than the weakest component.

## Parallel — at least one must work (redundancy)
$$R_{\text{parallel}} = 1-(1-R_1)(1-R_2)\cdots(1-R_n)$$
(the "at least one" rule from [[Probability Rules]]).

## Bottom-up analysis
Reduce the network step by step: replace each innermost series or parallel block with a single equivalent component, then repeat.

### Example
Components A ($0.9$) and B ($0.8$) in parallel, then in series with C ($0.95$):
- A ∥ B: $1-(0.1)(0.2)=0.98$
- with C in series: $0.98\times0.95=0.931$

### Example — duplicating a weak part
Single component $R=0.7$. Two in parallel: $1-0.3^2=0.91$. Three: $1-0.3^3=0.973$.
