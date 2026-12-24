---
tags: [maths2, probability, counting]
week: 7
aliases: [Permutations, Combinations, Binomial coefficient, n choose k]
---
# Combinatorics

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L21)

## Permutations — orderings of $k$ items
$$k! = k(k-1)\cdots2\cdot1,\qquad 0!=1.$$
$ABC$ → $ABC, ACB, BAC, BCA, CAB, CBA$: $3!=6$.

Ordered selections of $k$ from $n$: $\dfrac{n!}{(n-k)!}=n(n-1)\cdots(n-k+1)$.

## Combinations — choose $k$ from $n$, order irrelevant
$$\binom nk = {}^nC_k = \frac{n!}{k!\,(n-k)!}$$
Each unordered set appears $k!$ times among the ordered selections, hence divide by $k!$.

- $\binom63=\dfrac{6\cdot5\cdot4}{3\cdot2\cdot1}=20$ (ABC, ABD, …, DEF).
- National Lottery (6 from 49): $\binom{49}6=13\,983\,816$, so $P(\text{win})\approx 7.2\times10^{-8}$.

> [!tip] Calculators
> $15!\approx1.3\times10^{12}$ — cancel factorials before multiplying. MATLAB `nchoosek`, Mathematica `Binomial`.

## Coin-toss question
Four tosses: $P(HHHH)=P(HHTT)=P(HTTH)=\tfrac1{16}$ — every **specific** sequence is equally likely. But $P(\text{exactly 2 heads})=\binom42/16=\tfrac6{16}$ — this is where $\binom nk$ enters the [[Binomial Distribution]].
