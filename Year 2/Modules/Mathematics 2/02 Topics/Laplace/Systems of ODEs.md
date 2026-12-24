---
tags: [maths2, laplace, odes, systems, method]
week: 3
aliases: [Coupled ODEs, Cramer's rule]
---
# Systems of ODEs (via Laplace)

Part of [[Laplace MOC]] · [[Maths 2 Week 03 - Laplace for ODEs and Systems]] (L8–L9) · HELM 20.4

## Method
1. Transform **every** equation, inserting the ICs. Unknowns become $X(s), Y(s)$ (or $I_1(s), I_2(s)$).
2. Solve the **linear algebraic** system — inverse matrix, Gaussian elimination or **Cramer's rule**.
3. Partial fractions, invert.

### Cramer's rule (2×2)
$$\begin{cases}a_{11}X+a_{12}Y=b_1\\ a_{21}X+a_{22}Y=b_2\end{cases}\Rightarrow X=\frac{\begin{vmatrix}b_1&a_{12}\\b_2&a_{22}\end{vmatrix}}{\Delta},\quad Y=\frac{\begin{vmatrix}a_{11}&b_1\\a_{21}&b_2\end{vmatrix}}{\Delta},\quad \Delta=\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix}.$$

## Worked example (lecture Task 1a)
$x' = y,\ y' = x$, with $x(0)=1,\ y(0)=0$.
$$\begin{aligned} sX - 1 &= Y \\ sY - 0 &= X \end{aligned}
\Rightarrow \begin{pmatrix}s & -1\\ -1 & s\end{pmatrix}\begin{pmatrix}X\\Y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix},\quad \Delta = s^2-1.$$
Cramer: $X=\dfrac{\begin{vmatrix}1&-1\\0&s\end{vmatrix}}{s^2-1}=\dfrac{s}{s^2-1}$, $Y=\dfrac{\begin{vmatrix}s&1\\-1&0\end{vmatrix}}{s^2-1}=\dfrac{1}{s^2-1}$.
Partial fractions: $X=\tfrac12\left(\tfrac1{s-1}+\tfrac1{s+1}\right)$, $Y=\tfrac12\left(\tfrac1{s-1}-\tfrac1{s+1}\right)$ ⇒ $\boxed{x=\cosh t,\ y=\sinh t}$.

Lecture Task 1(b) (answer on slides): $x = e^{3t}(2\cos3t+2\sin3t)$-type solutions — complex roots of $\Delta$ give $e^{\alpha t}\cos/\sin$ terms. Task 2 (coupled 2nd-order pair with $\sin t$, $\cos t$ forcing) needs **both** ICs for each unknown.

## Coupled circuit (L9)
Step input of height 100 V: $V(s)=100/s$. Transforming the two loop equations with $i_1(0)=i_2(0)=0$, solving for $I_1, I_2$ and inverting gives currents that both tend to the **steady state 500** as $t\to\infty$ (check with the final-value idea: $\lim_{s\to0}sI(s)$).

## Coupled masses (second order)
Two masses and springs give two coupled 2nd-order ODEs. After transforming and Cramer, partial fractions in $s^2$ give terms like $\dfrac{s}{s^2+2}$ and $\dfrac{\sqrt6}{s^2+6}$, so
$$y_1(t) = \cos\sqrt2\,t + \sin\sqrt6\,t$$
(and similarly $y_2$): each mass moves as a **superposition of two normal modes** with $\omega=\sqrt2,\sqrt6$; undamped ⇒ vibrates forever.

Related: [[Transfer Functions]] (block-diagram view of coupled systems)
