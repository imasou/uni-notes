---
tags: [maths2, probability, distribution]
week: 8
aliases: ["U(a,b)"]
---
# Uniform distribution

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L23)

$X\sim U(\alpha_1,\alpha_2)$:
$$f(x)=\begin{cases}\dfrac{1}{\alpha_2-\alpha_1}&\alpha_1\le x\le\alpha_2\\0&\text{otherwise}\end{cases}$$
$$F(x)=\frac{x-\alpha_1}{\alpha_2-\alpha_1}\ (\text{on the range}),\quad E[X]=\frac{\alpha_1+\alpha_2}2,\quad \operatorname{Var}(X)=\frac{(\alpha_2-\alpha_1)^2}{12}.$$

## Where it occurs
1. Waiting time from a random arrival until a **regular** event (e.g. a bus every 10 min ⇒ wait $\sim U(0,10)$, mean 5 min).
2. Simulation: random number generators give $U(0,1)$, which can be transformed into other distributions.
3. Component sizes within a tolerance band.
4. Rounding errors.
