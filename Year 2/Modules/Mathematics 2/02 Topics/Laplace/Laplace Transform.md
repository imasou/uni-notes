---
tags: [maths2, laplace, formula, exam]
week: 2
aliases: [Laplace transform table, Inverse Laplace transform, Shift theorems]
---
# Laplace transform

Part of [[Laplace MOC]] · [[Maths 2 Week 02 - Laplace Transform]] · HELM 20.2–20.3 · Exam Problem 2

## Definition
$$\mathcal{L}\{f(t)\} = F(s) = \int_0^\infty f(t)\,e^{-st}\,dt$$
defined for $s$ large enough that the integral converges.

### From the definition
- $\mathcal{L}\{1\} = \int_0^\infty e^{-st}dt = \left[-\tfrac1se^{-st}\right]_0^\infty = \tfrac1s$, $s>0$.
- $\mathcal{L}\{e^{-at}\} = \int_0^\infty e^{-(s+a)t}dt = \dfrac1{s+a}$, $s>-a$.
- $\mathcal{L}\{te^{-2t}\}=\int_0^\infty te^{-(s+2)t}dt$. By parts ($u=t$, $dv=e^{-(s+2)t}dt$): $\left[-\tfrac{t}{s+2}e^{-(s+2)t}\right]_0^\infty + \tfrac1{s+2}\int_0^\infty e^{-(s+2)t}dt = 0 + \dfrac1{(s+2)^2}$, $s>-2$. *(Exam Problem 2a.)*

## Table (exam sheet)
| $f(t)$ (causal) | $F(s)$ |
|---|---|
| $u(t)$ | $\dfrac1s$ |
| $t^n u(t)$ | $\dfrac{n!}{s^{n+1}}$ |
| $e^{-at}u(t)$ | $\dfrac1{s+a}$ |
| $\sin at\,u(t)$ | $\dfrac{a}{s^2+a^2}$ |
| $\cos at\,u(t)$ | $\dfrac{s}{s^2+a^2}$ |
| $e^{-at}\sin bt\,u(t)$ | $\dfrac{b}{(s+a)^2+b^2}$ |
| $e^{-at}\cos bt\,u(t)$ | $\dfrac{s+a}{(s+a)^2+b^2}$ |
| $\delta(t)$ | $1$ |
| $\delta(t-a)$ | $e^{-as}$ |

## Properties
| Property | Statement |
|---|---|
| Linearity | $\mathcal{L}\{\alpha f+\beta g\}=\alpha F+\beta G$ |
| First shift ($s$-shift) | $\mathcal{L}\{e^{-at}f(t)\}=F(s+a)$ |
| Second shift ($t$-shift) | $\mathcal{L}\{f(t-a)u(t-a)\}=e^{-as}F(s)$ |
| Multiplication by $t$ | $\mathcal{L}\{tf(t)\}=-F'(s)$ |
| Derivative | $\mathcal{L}\{f'\}=sF-f(0)$ |
| Second derivative | $\mathcal{L}\{f''\}=s^2F-sf(0)-f'(0)$ |
| Convolution | $\mathcal{L}\{f*g\}=F(s)G(s)$ — see [[Convolution]] |

So e.g. $\mathcal{L}\{te^{-at}\}=\dfrac{1}{(s+a)^2}$ (first shift on $t\mapsto 1/s^2$) — matches the from-definition result.

## Inverse transform
$\mathcal{L}^{-1}\{F(s)\}=f(t)$ (causal). Strategy:
1. [[Partial Fractions]] on $F(s)$.
2. Complete the square for irreducible quadratics: $s^2+4s+13=(s+2)^2+9$ → $e^{-2t}\cos3t$, $e^{-2t}\sin3t$.
3. Pull out $e^{-as}$ factors → delay by $a$ (second shift).
4. Read off the table.

### Example (exam 2b)
$$\mathcal{L}^{-1}\left\{\frac{1}{s^2+4s+3}\right\} = \mathcal{L}^{-1}\left\{\frac{1/2}{s+1}-\frac{1/2}{s+3}\right\} = \tfrac12\left(e^{-t}-e^{-3t}\right)u(t).$$

### Example — completing the square
$$\mathcal{L}^{-1}\left\{\frac{s+3}{s^2+4s+13}\right\} = \mathcal{L}^{-1}\left\{\frac{(s+2)+1}{(s+2)^2+9}\right\} = e^{-2t}\left(\cos3t+\tfrac13\sin3t\right)u(t).$$

Next: [[Solving ODEs with Laplace]]
