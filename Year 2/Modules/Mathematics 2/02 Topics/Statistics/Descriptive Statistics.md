---
tags: [maths2, statistics, formula]
week: 9
aliases: [Sample mean, Sample variance, Median, Mode, Skewness, Histogram]
---
# Descriptive statistics

Part of [[Statistics MOC]] · [[Maths 2 Week 09 - Normal Distribution and CLT]] (L26–L27) · [[Maths 2 Week 10 - Confidence Intervals and Acceptance Sampling]] (L28) · deck [[ProbPP5.pdf]]

## Types of data
- **Qualitative / nominal** — a word (blood group, colour)
- **Ordinal** — ordered categories (much improved … much worse)
- **Quantitative** — numbers: **discrete** (counts: accidents, calls) or **continuous** (time, weight)

Display: discrete → frequency table + **bar chart**; continuous → grouped frequency table + **histogram** (area ∝ frequency).

## Measures of location
| | Definition | Notes |
|---|---|---|
| Mean | $\bar x=\dfrac1n\sum x_i$ | pulled by outliers/tails |
| Median | middle value: $x_{((n+1)/2)}$ if $n$ odd; average of the $\tfrac n2$-th and $(\tfrac n2+1)$-th if $n$ even | robust |
| Mode | most frequent value (continuous: midpoint of tallest histogram bar) | needs lots of data |

e.g. 3, 7, 1, 9, 4 → sorted 1, 3, 4, 7, 9 → median 4.

## Skewness
- **Positive (right) skew**: long tail of high values, mean > median.
- **Negative (left) skew**: long tail of low values, mean < median.
- Symmetric: mean ≈ median.

> Lecture question: most observations lie **above** the mean → the mean is dragged down by a few very low values → **negatively skewed**.

## Spread
$$s^2=\frac{1}{n-1}\sum_{i=1}^n(x_i-\bar x)^2=\frac{1}{n-1}\left(\sum x_i^2-n\bar x^2\right),\qquad s=\sqrt{s^2}$$
Divide by $n-1$ (not $n$) for an **unbiased** estimate — see [[Maximum Likelihood and Sampling Bias]]. $s$ has the same units as the data.

### Frequency data
Values (or class midpoints) $x_i$ with frequencies $f_i$, $n=\sum f_i$:
$$\bar x=\frac{\sum f_ix_i}{n},\qquad s^2=\frac{\sum f_i(x_i-\bar x)^2}{n-1}=\frac{\sum f_ix_i^2-n\bar x^2}{n-1}$$
If every $f_i=1$ this is the ordinary formula.

**Accident data** (80 drivers, 55/80 ≈ 69% had no accident): $s^2\approx2.096$, $s\approx1.45$ accidents.

**Quick check, $n=3$**: deviations $-2, 2, 0$ ⇒ $s^2=\dfrac{4+4+0}{2}=4$, $s=2$.
