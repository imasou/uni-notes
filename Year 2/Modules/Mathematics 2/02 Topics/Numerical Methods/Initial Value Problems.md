---
tags: [maths2, numerical, definitions]
week: 5
aliases: [IVP]
---
# Initial value problems

Part of [[Numerical Methods MOC]] · [[Maths 2 Week 05 - Numerical Methods]] (L13)

> [!key] An IVP has two parts
> 1. A **model** of the process: a differential equation.
> 2. An **initial value** at some value of the independent variable.

Example: [[Newton's Law of Cooling]] $\theta'=-k(\theta-\theta_s)$, $\theta(0)=\theta_0$, exact solution $\theta_s+(\theta_0-\theta_s)e^{-kt}$.

## Model problem
$$\frac{dy}{dt}=f(t,y),\quad t>0,\qquad y(0)=y_0.$$

## What a numerical solution looks like
Equally spaced times $t_n = nh$ (step $h$). A numerical solution is a sequence $y_0, y_1, y_2,\dots$ with $y_n\approx y(nh)$; $y_0$ is exact.

A **time step** moves the approximation from $t_n$ to $t_{n+1}$. *How* we use the ODE to do this defines the method:
- forward difference / rectangle → [[Euler's Method]]
- trapezium on $\int f\,dt$ → [[Trapezium Method]]

Use problems with known exact solutions (e.g. $y'=y$, $y=e^t$) to measure accuracy → [[Order of Accuracy and Stability]].

Two separate accuracy questions: (1) how well does the ODE model reality? (2) how well does the method solve the ODE? Numerical methods only address (2).
