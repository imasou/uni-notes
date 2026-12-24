---
tags: [moc, numerical, maths2-y2]
---
# Numerical methods — map of content

← [[00 Mathematics 2 Home]] · Week: [[Maths 2 Week 05 - Numerical Methods]] · HELM 32.1 [[32_1_init_val_probs.pdf]]

- [[Initial Value Problems]] — the model problem $y'=f(t,y)$, $y(0)=y_0$
- [[Euler's Method]] — explicit, first order
- [[Trapezium Method]] — implicit, second order
- [[Order of Accuracy and Stability]] — error tables, log-log slopes, blow-up

| | Euler | Trapezium |
|---|---|---|
| Formula | $y_{n+1}=y_n+hf_n$ | $y_{n+1}=y_n+\tfrac h2(f_n+f_{n+1})$ |
| Type | explicit | implicit |
| Local error per step | $O(h^2)$ | $O(h^3)$ |
| Global error | $O(h)$ — first order | $O(h^2)$ — second order |
| Halve $h$ → error | ÷2 | ÷4 |
| Stability on $y'=-ky$ | only if $hk<2$ | all $h>0$ |
