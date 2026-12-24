---
tags: [maths2, statistics, quality, exam]
week: 10
aliases: [OC curve, Operating characteristic, Producer's risk, Consumer's risk, Sampling plan]
---
# Acceptance sampling

Part of [[Statistics MOC]] · [[Maths 2 Week 10 - Confidence Intervals and Acceptance Sampling]] (L30) · [[Maths 2 Week 11 - Reliability and Exam Prep]] (L31) · deck [[ProbPP8 (4).pdf]] · tables [[Acceptance Sampling Tables]] · Exam Problem 5

Large batches; inspect a small sample to decide whether the defective proportion $p$ is low enough.

## One-stage plan $(n, c)$
Sample $n$ items, $X$ = number defective. **Reject if $X>c$**, accept if $X\le c$.
Large batch ⇒ $X\sim B(n,p)$ ([[Binomial Distribution]]).

### Operating characteristic (OC) curve
$$L(p)=P(\text{accept})=P(X\le c)=\sum_{k=0}^{c}\binom nk p^k(1-p)^{n-k}$$
Decreasing in $p$. Lowering $c$ (reject if >2 instead of >3) ⇒ more rejections ⇒ $L(p)$ **lower** for every $p$.

### Risks
- **Acceptable quality level** $p_1$ (want to accept) · **Unacceptable quality level** $p_2$ (want to reject).
- **Producer's risk** $\alpha=P(\text{reject}\mid p=p_1)=1-L(p_1)$
- **Consumer's risk** $\beta=P(\text{accept}\mid p=p_2)=L(p_2)$

Ideal: $L=1$ for $p\le p_1$, $L=0$ for $p\ge p_2$ — impossible without inspecting everything. Agree $\alpha,\beta,p_1,p_2$, then read $n,c$ from the [[Acceptance Sampling Tables]] (given for $\alpha=\beta=0.1$ and $0.05$).

## Worked examples
**Using the table**: $p_1=2\%$, $p_2=6\%$, $\alpha=\beta=10\%$ ⇒ $n=153$, $c=5$: sample 153, reject if more than 5 defective.

**Using the table**: $p_1=1\%$, $p_2=3\%$, $\alpha=\beta=5\%$ ⇒ $n=521$, $c=9$: reject if more than 9 (10 or more).

**Calculating the risks**: $n=100$, $c=2$, $p_1=0.01$, $p_2=0.05$.
- $\alpha=1-L(0.01)=1-\big[0.99^{100}+100(0.01)(0.99)^{99}+\binom{100}{2}(0.01)^2(0.99)^{98}\big]=1-(0.3660+0.3697+0.1849)\approx0.079$
- $\beta=L(0.05)=0.95^{100}+100(0.05)(0.95)^{99}+4950(0.05)^2(0.95)^{98}\approx0.118$

**What increases the consumer's risk?**
- Raise acceptable level to 2% — no ($\beta$ depends only on $p_2$)
- Lower unacceptable level to 4% — **yes** (more likely to accept at $p=0.04$ than at $0.05$)
- Reject if more than 1 — no (fewer acceptances ⇒ lower $\beta$)

## Two-stage plans
1. Sample $n_1$; $X_1$ = defectives. Accept if $X_1\le c_1$; reject if $X_1>c_2$.
2. If $c_1<X_1\le c_2$, sample $n_2$ more; accept if $X_2\le c_3$, else reject.

**Example**: $n_1=75$, accept if $X_1<2$, reject if $X_1>3$; otherwise sample 120 more and reject if $X_2>4$. With $p=0.02$:
$$P(\text{reject})=P(X_1>3)+\big[P(X_1=2)+P(X_1=3)\big]P(X_2>4)\approx0.099.$$
Compared with the $n=153,c=5$ single plan: similar OC curve but on average 75–132 items instead of 153.
**But**: hard to choose $n_1,n_2,c_1,c_2,c_3$; less parallelisable. Variant: pool both samples for the final decision.

## Critique
Too far downstream (better to find where faults arise); 0/1 data is inefficient (needs big samples); continuous quality measurements give earlier warning; ignores prior info on defect rates.
