---
tags: [formula-sheet, statistics, exam, maths2-y2]
---
# Standard Normal tables

Part of [[Maths 2 Formula Sheet]] · original (full table): [[Normal_Tables.pdf]]

![[Normal_Tables.pdf]]

## How to read it
The course statistical tables use $Q(z)=P(Z<z)$ (often written $\Phi(z)$). The sheet also includes the **Student $t$ table**: rows are degrees of freedom $\nu$ (1–30, 32, …, 50, 60, …, 100, $\infty$), columns are $Q=0.95, 0.975, 0.99, 0.995, 0.999$ with the tail areas $0.05, 0.025, 0.01, 0.005, 0.001$ underneath (one tail). For a two-sided 95% interval use $Q=0.975$.

For negative $z$ use symmetry:
$$P(Z<-z)=1-P(Z<z),\qquad P(Z>z)=1-\Phi(z),\qquad P(a<Z<b)=\Phi(b)-\Phi(a).$$

## Interpolating between table entries (Week 9, L25)
$Q(1.356)$: table gives $Q(1.35)=0.9115$, $Q(1.36)=0.9131$.
Fraction of the way: $B=\dfrac{1.356-1.35}{1.36-1.35}=0.6$, $A=1-B=0.4$.
$Q(1.356)\approx0.4\,Q(1.35)+0.6\,Q(1.36)=0.9125$.

## Values worth memorising
| $z$ | $\Phi(z)$ | use |
|---|---|---|
| 0.5 | 0.6915 | |
| 1.0 | 0.8413 | ±1σ ≈ 68% |
| 1.282 | 0.9000 | 80% two-sided / 90% one-sided |
| 1.54 | 0.9382 | thermometer example |
| 1.645 | 0.9500 | 90% two-sided / 95% one-sided |
| 1.96 | 0.9750 | **95% two-sided** |
| 2.0 | 0.9772 | ±2σ ≈ 95.4% |
| 2.326 | 0.9900 | 99% one-sided |
| 2.576 | 0.9950 | **99% two-sided** |
| 3.0 | 0.9987 | ±3σ ≈ 99.7% |

$t$ table: the last row ($\nu=\infty$) equals the Normal values 1.6449, 1.9600, 2.5758. See [[Confidence Intervals]].
