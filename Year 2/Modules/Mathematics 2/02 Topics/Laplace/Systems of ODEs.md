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

## Worked example with complex roots (lecture Task 1b)
$x'=4x-2y,\ y'=5x+2y$, with $x(0)=2,\ y(0)=-2$.
$$\begin{pmatrix}s-4 & 2\\ -5 & s-2\end{pmatrix}\begin{pmatrix}X\\Y\end{pmatrix}=\begin{pmatrix}2\\-2\end{pmatrix},\quad \Delta=s^2-6s+18=(s-3)^2+9.$$
Cramer: $X=\dfrac{2s}{\Delta}=\dfrac{2(s-3)+6}{(s-3)^2+9}$, $Y=\dfrac{18-2s}{\Delta}=\dfrac{-2(s-3)+12}{(s-3)^2+9}$.
Invert with the first shift theorem:
$$\boxed{x=e^{3t}(2\cos3t+2\sin3t),\quad y=e^{3t}(-2\cos3t+4\sin3t)}.$$

Task 2 (coupled 2nd-order pair with $\sin t$, $\cos t$ forcing) needs **both** ICs for each unknown.

## Coupled circuit (L9)
Two loops with $L_1=0.8$ H, $L_2=1$ H, $R_1=1.4\,\Omega$, $R_2=1\,\Omega$, a 100 V step and $i_1(0)=i_2(0)=0$:
$$\begin{aligned}0.8\,i_1'+1.4\,i_1+(i_1-i_2)&=100\\ i_2'+(i_2-i_1)&=0\end{aligned}$$
Divide the first by 0.8 and transform:
$$\begin{aligned}(s+3)I_1-1.25I_2&=\frac{125}{s}\\ -I_1+(s+1)I_2&=0\end{aligned}\qquad \Delta=(s+\tfrac12)(s+\tfrac72)$$
so $I_1=\dfrac{125(s+1)}{s\Delta}$ and $I_2=\dfrac{125}{s\Delta}$. Partial fractions give
$$i_1=\frac{500}{7}-\frac{125}{3}e^{-t/2}-\frac{625}{21}e^{-7t/2},\qquad i_2=\frac{500}{7}-\frac{250}{3}e^{-t/2}+\frac{250}{21}e^{-7t/2}.$$
Both currents tend to the **steady state $500/7\approx71.4$ A** (check: $\lim_{s\to0}sI(s)$).

## Coupled masses (second order)
Two masses and springs give two coupled 2nd-order ODEs. After transforming and Cramer, partial fractions in $s^2$ give terms like $\dfrac{s}{s^2+2}$ and $\dfrac{\sqrt6}{s^2+6}$, so
$$y_1(t) = \cos\sqrt2\,t + \sin\sqrt6\,t$$
(and similarly $y_2$): each mass moves as a **superposition of two normal modes** with $\omega=\sqrt2,\sqrt6$; undamped ⇒ vibrates forever.

Related: [[Transfer Functions]] (block-diagram view of coupled systems)
