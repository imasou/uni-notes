---
tags: [maths2, statistics, formula, exam]
week: 10
aliases: [CI, t-distribution, Confidence interval]
---
# Confidence intervals

Part of [[Statistics MOC]] · [[Maths 2 Week 10 - Confidence Intervals and Acceptance Sampling]] (L28–L29) · deck [[ProbPP6.pdf]] · Exam Problem 4

## Idea
By the [[Central Limit Theorem and Normal Approximations|CLT]], $\bar X\sim N(\mu,\sigma^2/n)$, so 95% of the time $\bar X$ lies in $\mu\pm1.96\sigma/\sqrt n$. Turn it round (Bayes with a flat prior: $P(\mu\mid\bar X)\propto\exp\!\left(-\tfrac{(\bar X-\mu)^2}{2\sigma^2/n}\right)$, symmetric in $\bar X$ and $\mu$) to get an interval for the unknown $\mu$.

## Formulas
| Situation | $100(1-p)\%$ CI for $\mu$ |
|---|---|
| $\sigma$ known (or $n$ large so $\sigma\approx s$) | $\bar X\pm z\,\dfrac{\sigma}{\sqrt n}$, $\ \Phi(z)=1-\tfrac p2$ |
| $\sigma$ unknown, Normal data, small $n$ | $\bar X\pm t_{\nu}\,\dfrac{s}{\sqrt n}$, $\ \nu=n-1$ |
| Proportion $\hat p=X/n$ ($n$ large) | $\hat p\pm z\sqrt{\dfrac{\hat p(1-\hat p)}{n}}$ |

Two-sided $z$: 90% → 1.645, **95% → 1.96**, 99% → 2.576. One-sided 95% → **1.645** (all 5% in one tail).
Higher confidence costs width: 99% is ~31% wider than 95%.

## Interpretation
> [!key] Frequency interpretation
> If we repeated the sampling many times, ~95% of the intervals computed would contain the true $\mu$. The true $\mu$ never moves; the interval does.

**Component weights** (500 sampled, 95% CI $0.105\pm0.003$ kg). Correct: "we're 95% confident the true mean is in this range". **Wrong**: "95% of components weigh in this range" — individual weights spread $\pm1.96\sigma$, about $\sqrt{500}\approx22$ times wider. Also wrong: "on 95% of days the mean is in this range".

## Worked examples
**Fuel efficiency**: $n=100$, $\bar X=55.40$, $\sigma=1.2$ mpg. SE $=0.12$.
- 95%: $55.40\pm0.235$ ⇒ $(55.165,\ 55.635)$ mpg.
- 99%: $55.40\pm2.576(0.12)=55.40\pm0.309$ ⇒ $(55.09,\ 55.71)$.
- "95% of cars have efficiency in $(55.165, 55.635)$"? **No** — that's about the mean, not individual cars.

**Polling**: 350 of 1000 say Conservative. $\hat p=0.35$, SE $=\sqrt{0.35(0.65)/1000}=0.0151$ ⇒ $0.35\pm0.030$, i.e. 32%–38%. (Binomial data → Normal approx.)

**Steel plates** ($\sigma$ unknown): $n=10$, $\bar X=2.13$ kg, $s=0.25$ kg.
$\nu=9$, $t_9(0.975)=2.2622$, $s/\sqrt n=0.0791$ ⇒ $2.13\pm0.18$ kg. (Using $z=1.96$ wrongly gives $\pm0.155$, about 13% too narrow.)

## $t$-distribution
Like the Normal "pressed down": lower peak, fatter tails. $t_\nu$ (95% two-sided) for $\nu=1,5,10,20,\infty$: 12.71, 2.57, 2.23, 2.09, 1.96. Little difference once $n\gtrsim30$.
Use when: Normal data, **variance unknown**, small sample.

## What narrows a CI?
Lower confidence level ✓, larger $n$ ✓, smaller $\sigma$ ✓. A smaller sample **mean** does **not** change the width.

## One-sided bounds
$\mu\ge\bar X-1.645\dfrac{\sigma}{\sqrt n}$ ("strength is at least…"), $\mu\le\bar X+1.645\dfrac{\sigma}{\sqrt n}$ ("emission is at most…").
