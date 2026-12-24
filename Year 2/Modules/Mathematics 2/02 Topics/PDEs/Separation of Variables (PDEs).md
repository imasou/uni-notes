---
tags: [maths2, pdes, method, exam]
week: 6
---
# Separation of variables (PDEs)

Part of [[PDEs MOC]] · [[Maths 2 Week 06 - PDEs]] (L18) · HELM 25.3 · Exam Problem 3 (PDE option)
Compare [[Separation of Variables (ODEs)]] — different technique, same name.

Converts a PDE in $n$ independent variables into $n$ ODEs (here $n=2$).

## Recipe
1. **Assume** $u(x,t)=X(x)T(t)$ (or $X(x)Y(y)$).
2. **Substitute** and divide by $XT$ so each side depends on one variable only.
3. A function of $x$ = a function of $t$ for all $x,t$ ⇒ both equal a **separation constant** ($-\lambda^2$, $0$ or $+\lambda^2$).
4. Solve the two ODEs ([[PDE Basics#ODE results you need (from Second-Order Linear ODEs)|key ODE results]]).
5. Apply the **boundary conditions** → allowed $\lambda$ (eigenvalues, e.g. $n\pi/L$). Choose the sign of the constant so non-trivial solutions exist.
6. **Superpose** the product solutions; apply the **initial conditions** to fix coefficients.

> [!tip] Choosing the sign
> Zero BCs at both ends in $x$ need $X$ oscillatory ⇒ $X''/X=-\lambda^2$. A positive constant gives $e^{\pm\lambda x}$, which can't vanish at two points unless identically zero.

## The three separated ODE pairs
| PDE | $X$ equation | other equation |
|---|---|---|
| Heat $u_{xx}=\frac1ku_t$ | $X''+\lambda^2X=0$ | $T'+k\lambda^2T=0$ |
| Wave $u_{xx}=\frac1{c^2}u_{tt}$ | $X''+\lambda^2X=0$ | $T''+c^2\lambda^2T=0$ |
| Laplace $u_{xx}+u_{yy}=0$ | $X''+\lambda^2X=0$ | $Y''-\lambda^2Y=0$ |

## Derivation for heat
$X''T=\frac1kXT' \Rightarrow \dfrac{X''}{X}=\dfrac1k\dfrac{T'}{T}=-\lambda^2$. See [[Heat Equation]] for the full worked example $u=5\sin(4\pi x)e^{-16\pi^2t}$.

## Derivation for wave
$X''T=\frac1{c^2}XT''\Rightarrow\dfrac{X''}X=\dfrac1{c^2}\dfrac{T''}T=-\lambda^2$. See [[Wave Equation]].

## Derivation for Laplace
$X''Y+XY''=0\Rightarrow\dfrac{X''}{X}=-\dfrac{Y''}{Y}=-\lambda^2$. See [[Laplace's Equation]].
