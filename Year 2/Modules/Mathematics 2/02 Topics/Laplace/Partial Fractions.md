---
tags: [maths2, laplace, algebra, method]
week: 2
---
# Partial fractions

Part of [[Laplace MOC]] · [[Maths 2 Week 02 - Laplace Transform]] · handout [[2026-PartialFractions.pdf]]

Split a rational function into simple pieces you can integrate or [[Laplace Transform|inverse-transform]] from the table.

## Step 0 — make it proper
If $\deg(\text{numerator})\ge\deg(\text{denominator})$, **divide first**.
$$\frac{x^3+4x^2-x+1}{x(x-1)} = x+5+\frac{4x+1}{x(x-1)}.$$

## Rules for a proper $f(x)/g(x)$
| Factor of $g$ | Terms to assign |
|---|---|
| $(x-r)$ | $\dfrac{A}{x-r}$ |
| $(x-r)^m$ (repeated) | $\dfrac{A_1}{x-r}+\dfrac{A_2}{(x-r)^2}+\dots+\dfrac{A_m}{(x-r)^m}$ |
| $x^2+px+q$ irreducible | $\dfrac{Bx+C}{x^2+px+q}$ |
| $(x^2+px+q)^n$ | $\dfrac{B_1x+C_1}{x^2+px+q}+\dots+\dfrac{B_nx+C_n}{(x^2+px+q)^n}$ |

## Finding the constants
- **Cover-up / substitution**: multiply through, then put $x=$ each root. For $\dfrac{cx+d}{(x-a)(x-b)} = \dfrac A{x-a}+\dfrac B{x-b}$: $A=\dfrac{ca+d}{a-b}$, $B=\dfrac{cb+d}{b-a}$.
- **Compare coefficients** for the rest (repeated and quadratic factors).

## Worked
$$\frac{4x+1}{x(x-1)}=\frac Ax+\frac B{x-1}:\quad 4x+1=A(x-1)+Bx \Rightarrow x=0: A=-1;\ x=1: B=5.$$
$$\int\frac{x^3+4x^2-x+1}{x(x-1)}dx = \frac{x^2}2+5x-\ln|x|+5\ln|x-1|+C.$$

Denominator $1+x^2$: split the numerator to match known integrals,
$$\int\frac{ax+b}{1+x^2}dx = \frac a2\ln(1+x^2)+b\arctan x + C.$$

## Laplace-style (repeated factor, exam 2c)
$$\frac{1}{(s+1)^2(s+3)} = \frac{A}{s+1}+\frac{B}{(s+1)^2}+\frac{C}{s+3}$$
$1 = A(s+1)(s+3)+B(s+3)+C(s+1)^2$.
- $s=-1$: $1=2B \Rightarrow B=\tfrac12$
- $s=-3$: $1=4C \Rightarrow C=\tfrac14$
- $s^2$ coefficients: $0=A+C \Rightarrow A=-\tfrac14$
