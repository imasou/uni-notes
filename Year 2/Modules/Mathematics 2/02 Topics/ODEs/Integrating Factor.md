---
tags: [maths2, odes, first-order, method, exam]
week: 1
aliases: [I.F., Linear first-order ODEs]
---
# Integrating factor

Part of [[ODEs MOC]] · [[Maths 2 Week 01 - ODE Refresher]] · Exam Problem 1a / 3a

> [!key] Key point
> The linear ODE in **standard form**
> $$\frac{dy}{dx} + f(x)\,y = g(x)$$
> has integrating factor $\;\text{I.F.} = \exp\!\left(\int f(x)\,dx\right)$ (no constant needed).

## Recipe
1. **Standard form**: divide so the coefficient of $y'$ is 1.
2. Integrate the coefficient of $y$: $\int f(x)\,dx$.
3. I.F. $= e^{\int f\,dx}$.
4. Multiply through: LHS becomes $\dfrac{d}{dx}\big(\text{I.F.}\cdot y\big)$ — the equation is now [[Exact Equations|exact]].
5. Integrate: $\text{I.F.}\cdot y = \int \text{I.F.}\cdot g(x)\,dx + C$. Divide by I.F.

## Examples of finding the I.F.
| ODE | Standard form | I.F. |
|---|---|---|
| $x y' + 2xy = xe^{-2x}$ | $y' + 2y = e^{-2x}$ | $e^{2x}$ |
| $t i' + 2t i = te^{-2t}$ | $i'+2i=e^{-2t}$ | $e^{2t}$ |
| $y' - (\tan x)y = 1$ | as is | $e^{-\int\tan x\,dx}=e^{\ln\cos x}=\cos x$ |
| $x^2y'+3xy=x^3$ | $y'+\tfrac3x y = x$ | $e^{3\ln x}=x^3$ |

So $y' - (\tan x) y = 1 \Rightarrow (y\cos x)' = \cos x \Rightarrow y\cos x = \sin x + C \Rightarrow y = \tan x + C\sec x$.

## Engineering example — LR circuit
$$L\frac{di}{dt} + Ri = E\cos\omega t \;\Rightarrow\; \frac{di}{dt}+\frac RL i = \frac EL\cos\omega t,\qquad \text{I.F.} = e^{Rt/L}.$$
$$\frac{d}{dt}\left(e^{Rt/L}i\right) = \frac EL e^{Rt/L}\cos\omega t$$
Integrating by parts:
$$\boxed{i(t) = \frac{E}{L^2\omega^2+R^2}\big(\omega L\sin\omega t + R\cos\omega t\big) + Ce^{-Rt/L}}$$
Steady-state oscillation + transient that decays. One arbitrary constant, as expected for a first-order ODE.

## Exam-style — $y' = t+1-y,\ y(0)=2$
Standard form $y'+y = t+1$, I.F. $e^t$: $(ye^t)' = (t+1)e^t \Rightarrow ye^t = te^t + C$ (since $\int (t+1)e^t dt = te^t$). So $y = t + Ce^{-t}$, $y(0)=2\Rightarrow C=2$: $\boxed{y = t+2e^{-t}}$. See [[Maths 2 Problem Set 2 - Worked Solutions]].

Related: [[RC Circuit High-Cut Filter]]
