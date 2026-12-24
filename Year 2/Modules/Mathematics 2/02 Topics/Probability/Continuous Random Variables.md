---
tags: [maths2, probability, definitions, exam]
week: 8
aliases: [pdf, cdf, Probability density function, Cumulative distribution function, Median]
---
# Continuous random variables

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L23) · deck [[ProbPP3 (2).pdf]] · Exam Problem 5

Takes values on a continuous scale (weights, strengths, times, lengths). $P(X=x)=0$ for any exact value; only intervals have probability.

## Probability density function (pdf) $f(x)$
$$P(a\le X\le b)=\int_a^b f(x)\,dx,\qquad f(x)\ge0,\qquad \int_{-\infty}^{\infty}f(x)\,dx=1.$$
$f(x)$ itself is a density, not a probability — it can exceed 1.

## Cumulative distribution function (cdf)
$$F(x)=P(X\le x)=\int_{-\infty}^x f(x')\,dx',\qquad f=F'.$$
$F$ rises from 0 to 1 and never decreases.

## Summaries
| | Formula |
|---|---|
| Mean | $\mu=\int_{-\infty}^\infty x f(x)\,dx$ |
| Variance | $\sigma^2=\int (x-\mu)^2f\,dx=\int x^2f\,dx-\mu^2$ |
| Median $m$ | $F(m)=\int_{-\infty}^m f\,dx=\tfrac12$ |
| Mode | $x$ where $f$ is maximum (may not be unique) |

Heavy tails can make the mean/variance undefined.

## Exam checklist for "find $k$, mean, $P$, cdf, median"
1. **Normalise**: $\int f=1$ → $k$.
2. **Mean**: $\int xf$ (use symmetry if obvious).
3. **Probability**: integrate over the range.
4. **CDF piecewise**: $0$ below the support, the integral inside, $1$ above.
5. **Median**: solve $F(m)=\tfrac12$; unique if $F$ strictly increasing on the support.

Worked: [[Maths 2 Problem Set 2 - Worked Solutions#Problem 5]] ($f=kt(6-t)$) and [[Maths 2 Problem Set 2 - Worked Solutions#Another Problem 5 (note 11 Dec)]] ($f=kt^{-3}$).

## Concept question (newborn weights)
Given $P(X<0)=0$, $P(X<20)=1$, which is **not** justified? → "$f$ is non-zero for all $0\le x<20$" — $f$ could be zero on parts of that range.
