---
tags: [maths2, odes, second-order, method, exam, formula]
week: 1
aliases: [Undetermined coefficients, Trial functions, Table B]
---
# Particular integrals (undetermined coefficients)

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · On the exam formula sheet: [[Laplace and PI Tables]]

A **particular integral** $y_p$ is *any* function satisfying $ay''+by'+cy=f(x)$. Find it by trying a function of the same form as $f(x)$, then matching coefficients.

## Table B — trial functions
| $f(x)$ on RHS | Trial $y_p$ |
|---|---|
| constant $c$ | constant $k$ |
| $ax+b$ | $Ax+B$ |
| polynomial degree $r$ | polynomial degree $r$ (all powers) |
| $a\cos kx$ | $A\cos kx + B\sin kx$ |
| $a\sin kx$ | $A\cos kx + B\sin kx$ |
| $ae^{kx}$ | $Ae^{kx}$ |
| $ae^{-kx}$ | $Ae^{-kx}$ |
| $e^{kx}$ when $e^{kx}$ is already in $y_{cf}$ | $Axe^{kx}$ |

> [!caution] Common slips
> - For $\cos$ or $\sin$, always include **both** cos and sin.
> - For $f(x)=x$, try $Ax+B$, **not** $Ax$ — the lecture example "where our approach fails" is exactly this: $y''-6y'+8y=x$ with $y=Ax$ gives $-6A+8Ax=x$, impossible. With $Ax+B$: $8A=1$, $8B-6A=0 \Rightarrow y_p=\tfrac x8+\tfrac3{32}$.
> - If the trial duplicates a term in $y_{cf}$, multiply by $x$.

## Worked examples
**$y''-y'-6y=e^{2x}$.** Try $Ae^{2x}$: $(4-2-6)A = 1 \Rightarrow A=-\tfrac14$, $y_p=-\tfrac14e^{2x}$.

**$y''+y'-2y = 3e^{-x}$.** Try $\alpha e^{-x}$: $(1-1-2)\alpha = 3 \Rightarrow \alpha=-\tfrac32$.

**$y''-6y'+8y=3\cos x$.** Try $A\cos x+B\sin x$:
$\cos$: $-A-6B+8A = 3 \Rightarrow 7A-6B=3$; $\sin$: $-B+6A+8B=0\Rightarrow 6A+7B=0$.
$A=\tfrac{21}{85},\ B=-\tfrac{18}{85}$.

**General solution of $y''+3y'-10y=3x^2$.** $y_{cf}=Ae^{2x}+Be^{-5x}$. Try $y_p=ax^2+bx+c$:
$2a + 3(2ax+b) - 10(ax^2+bx+c) = 3x^2$
- $x^2$: $-10a=3 \Rightarrow a=-0.3$
- $x$: $6a-10b=0 \Rightarrow b=-0.18$
- $1$: $2a+3b-10c=0 \Rightarrow c=-0.114$

$y = Ae^{2x}+Be^{-5x} - 0.3x^2 - 0.18x - 0.114$.

Related: [[Second-Order Linear ODEs]], [[Solving ODEs with Laplace]] (an alternative that needs no guessing)
