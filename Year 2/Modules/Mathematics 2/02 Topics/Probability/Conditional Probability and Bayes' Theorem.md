---
tags: [maths2, probability, formula]
week: 7
aliases: [Bayes' theorem, Total probability rule, Bayes]
---
# Conditional probability and Bayes' theorem

Part of [[Probability MOC]] · [[Maths 2 Week 07 - Probability]] (L20) · handout [[Bayes_theorem.pdf]]

## Total probability rule
If $A_1,\dots,A_k$ form a **partition** (mutually exclusive, exhaustive):
$$P(B)=\sum_{j=1}^k P(B\mid A_j)P(A_j).$$

## Bayes' theorem
From $P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A)$:
$$\boxed{P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}=\frac{P(B\mid A)P(A)}{\sum_j P(B\mid A_j)P(A_j)}}$$
If you have a model for how likely $B$ is given $A$, Bayes lets you infer $A$ from observing $B$ — the basis of learning from data (and of [[Confidence Intervals]] with a flat prior).

## Worked examples
### TV screens
10% defective ($D$); test flags 80% of defective, 20% false positives. $P(D\mid F)$?
$$P(F)=0.8(0.1)+0.2(0.9)=0.26,\qquad P(D\mid F)=\frac{0.08}{0.26}\approx 0.308.$$

### Witness in court
Cars 90% black, 10% grey; witness right 80% of the time; says "grey".
$$P(\text{grey}\mid\text{says grey})=\frac{0.8(0.1)}{0.8(0.1)+0.2(0.9)}=\frac{0.08}{0.26}\approx0.31.$$
More likely the car was black!

### Drugs test
99% reliable both ways, 1% of athletes take drugs.
$$P(\text{taker}\mid +)=\frac{0.99(0.01)}{0.99(0.01)+0.01(0.99)}=0.5.$$
Half of positives are innocent — **base rates matter**.

## Tree diagram method
```mermaid
flowchart LR
  S(( )) -->|"P(D)=0.1"| D[D]
  S -->|"0.9"| Dc[Dᶜ]
  D -->|"0.8"| F1["F: 0.08"]
  D -->|"0.2"| P1["Fᶜ: 0.02"]
  Dc -->|"0.2"| F2["F: 0.18"]
  Dc -->|"0.8"| P2["Fᶜ: 0.72"]
```
$P(D\mid F) = \dfrac{0.08}{0.08+0.18}$.
