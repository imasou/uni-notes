---
tags: [maths2, laplace, odes, method, exam]
week: 3
---
# Solving ODEs with the Laplace transform

Part of [[Laplace MOC]] · [[Maths 2 Week 03 - Laplace for ODEs and Systems]] · HELM 20.4 · Exam Problem 2b–2c

## Method
1. Take $\mathcal{L}$ of both sides, using
   $\mathcal{L}\{y'\}=sY-y(0)$, $\mathcal{L}\{y''\}=s^2Y-sy(0)-y'(0)$.
2. Solve the **algebraic** equation for $Y(s)$.
3. [[Partial Fractions]].
4. Invert with the [[Laplace Transform|table]] (and shift theorems). Write the answer as a causal function ($\times u(t)$).

Advantages over [[Particular Integrals|undetermined coefficients]]: ICs are built in, and step/impulse forcing is easy.

## Example 1 — RC circuit charging (L7)
$R\dfrac{dq}{dt}+\dfrac qC = v_0\,u(t)$, $q(0)=0$.
$$R\,sQ + \frac QC = \frac{v_0}{s} \Rightarrow Q = \frac{v_0/R}{s\,(s+\tfrac1{RC})} = Cv_0\left(\frac1s - \frac1{s+1/RC}\right)$$
$$\boxed{q(t) = Cv_0\left(1-e^{-t/RC}\right)u(t)}$$

## Example 2 — exam Problem 2(c)
$x''+4x'+3x=e^{-t}$, $x(0)=x'(0)=0$.
$$(s^2+4s+3)X = \frac{1}{s+1}\Rightarrow X = \frac{1}{(s+1)^2(s+3)} = -\frac{1/4}{s+1}+\frac{1/2}{(s+1)^2}+\frac{1/4}{s+3}$$
$$\boxed{x(t) = \left(-\tfrac14e^{-t}+\tfrac12te^{-t}+\tfrac14e^{-3t}\right)u(t)}$$
Check $x(0)=-\tfrac14+0+\tfrac14=0$ ✓.

## Example 3 — non-zero ICs
$y''+3y'+2y=0$, $y(0)=1$, $y'(0)=0$:
$s^2Y - s + 3(sY-1) + 2Y = 0 \Rightarrow Y=\dfrac{s+3}{(s+1)(s+2)} = \dfrac{2}{s+1}-\dfrac1{s+2}$ ⇒ $y = 2e^{-t}-e^{-2t}$.

## Example 4 — damped spring hit by a pulse (L8)
Forcing $F_0[u(t)-u(t-a)]$ gives $\dfrac{F_0(1-e^{-as})}{s}$ on the RHS. Solve for the undelayed part, then subtract the same expression delayed by $a$. Physically: damped oscillation about the new equilibrium while the force acts, then a damped oscillation about zero once it stops.

## Impulsive forcing
$\delta(t-a)$ on the RHS contributes $e^{-as}$ — see [[Dirac Delta Function]].

Next: [[Systems of ODEs]]
