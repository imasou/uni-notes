---
tags: [exam, worked-solutions, maths2-y2]
---
# Maths 2 Problem Set 2 (End Term) — worked solutions

← [[Maths 2 Exam Structure]] · Questions from [[20261210-W11-L3233-ES-FINAL_iPad.pdf]] and [[Week11_Note11Dec2026.pdf]]

> [!info]
> Full written solutions, checked numerically. Try each problem first — expand the callouts to reveal.

## Problem 1(a)
Solve $\dfrac{dy}{dt}=2t(y+2)$, $y(0)=1$, by separation of variables.

> [!success]- Solution
> $\displaystyle\int\frac{dy}{y+2}=\int2t\,dt \Rightarrow \ln|y+2|=t^2+C.$
> $t=0,\ y=1$: $\ln3=C$. So $y+2=3e^{t^2}$:
> $$y=3e^{t^2}-2.$$
> Check: $y'=6te^{t^2}=2t(3e^{t^2})=2t(y+2)$ ✓.

Method: [[Separation of Variables (ODEs)]]

## Problem 1(b)
$y''+y'-2y=4e^{2t}$, $y(0)=1$, $y'(0)=1$. (i) $y_{cf}$, (ii) $y_p$, (iii) full solution and check.

> [!success]- Solution
> **(i)** $k^2+k-2=0 \Rightarrow (k+2)(k-1)=0$, $k=1,-2$: $y_{cf}=Ae^t+Be^{-2t}$.
> **(ii)** Try $y_p=Ce^{2t}$ ($e^{2t}$ isn't in $y_{cf}$): $4C+2C-2C=4C=4 \Rightarrow C=1$. $y_p=e^{2t}$.
> **(iii)** $y=Ae^t+Be^{-2t}+e^{2t}$, $y'=Ae^t-2Be^{-2t}+2e^{2t}$.
> $y(0)=1$: $A+B+1=1 \Rightarrow A+B=0$.
> $y'(0)=1$: $A-2B+2=1 \Rightarrow A-2B=-1$.
> Subtract: $3B=1$, $B=\tfrac13$, $A=-\tfrac13$.
> $$y=-\tfrac13e^t+\tfrac13e^{-2t}+e^{2t}$$
> Check: $y(0)=-\tfrac13+\tfrac13+1=1$ ✓; $y'(0)=-\tfrac13-\tfrac23+2=1$ ✓.

Method: [[Second-Order Linear ODEs]], [[Particular Integrals]]

## Problem 2(a)
Show from the definition that $\mathcal{L}\{te^{-2t}u(t)\}=\dfrac1{(s+2)^2}$, $s>-2$.

> [!success]- Solution
> $\displaystyle\int_0^\infty te^{-(s+2)t}dt$. Parts with $u=t$, $dv=e^{-(s+2)t}dt$, $v=-\frac{e^{-(s+2)t}}{s+2}$:
> $$=\left[-\frac{te^{-(s+2)t}}{s+2}\right]_0^\infty+\frac1{s+2}\int_0^\infty e^{-(s+2)t}dt = 0+\frac1{s+2}\cdot\frac1{s+2}=\frac1{(s+2)^2}.$$
> The boundary term vanishes at $\infty$ only if $s+2>0$, i.e. $s>-2$.

## Problem 2(b)
$\mathcal{L}^{-1}\left\{\dfrac1{s^2+4s+3}\right\}$.

> [!success]- Solution
> $s^2+4s+3=(s+1)(s+3)$. $\dfrac1{(s+1)(s+3)}=\dfrac{A}{s+1}+\dfrac{B}{s+3}$: cover-up $A=\tfrac12$, $B=-\tfrac12$.
> $$\mathcal{L}^{-1}=\tfrac12\left(e^{-t}-e^{-3t}\right)u(t).$$

## Problem 2(c)
Solve $x''+4x'+3x=e^{-t}$, $x(0)=x'(0)=0$ by Laplace.

> [!success]- Solution
> $(s^2+4s+3)X=\dfrac1{s+1} \Rightarrow X=\dfrac1{(s+1)^2(s+3)}$.
> $\dfrac1{(s+1)^2(s+3)}=\dfrac A{s+1}+\dfrac B{(s+1)^2}+\dfrac C{s+3}$; $1=A(s+1)(s+3)+B(s+3)+C(s+1)^2$.
> $s=-1$: $B=\tfrac12$. $s=-3$: $C=\tfrac14$. $s^2$: $A+C=0\Rightarrow A=-\tfrac14$.
> $$x(t)=\left(-\tfrac14e^{-t}+\tfrac12te^{-t}+\tfrac14e^{-3t}\right)u(t)$$
> ($\tfrac1{(s+1)^2}\to te^{-t}$ by the first shift theorem.) Check $x(0)=0$ ✓, $x'(0)=\tfrac14+\tfrac12-\tfrac34=0$ ✓.

Method: [[Solving ODEs with Laplace]], [[Partial Fractions]]

## Problem 3
$\dfrac{dy}{dt}=t+1-y$, $y(0)=2$.

> [!success]- (a) Integrating factor
> $y'+y=t+1$, I.F. $e^t$: $(ye^t)'=(t+1)e^t$. Since $\int(t+1)e^tdt=te^t$: $ye^t=te^t+C$, $y=t+Ce^{-t}$. $y(0)=2\Rightarrow C=2$:
> $$y=t+2e^{-t}.$$

> [!success]- (b) Euler, $h=0.2$
> $f(t,y)=t+1-y$.
> - $f(0,2)=-1$ (slope) ⇒ $y_1=2+0.2(-1)=1.8\approx y(0.2)$
> - $f(0.2,1.8)=-0.6$ ⇒ $y_2=1.8+0.2(-0.6)=1.68\approx y(0.4)$

> [!success]- (c) Euler, $h=0.1$
> - $f(0,2)=-1$ ⇒ $y_1=1.9$
> - $f(0.1,1.9)=-0.8$ ⇒ $y_2=1.82\approx y(0.2)$

> [!success]- (d) Errors
> Exact $y(0.2)=0.2+2e^{-0.2}=1.837462$.
> - $h=0.2$: $|1.8-1.837462|=0.0375$
> - $h=0.1$: $|1.82-1.837462|=0.0175$
>
> Halving $h$ roughly halves the error (ratio ≈ 2.1): Euler is **first order**, error $\propto h$. Smaller $h$ is more accurate but needs more steps. (Exact $y(0.4)=1.740640$, so the $h=0.2$ error there is $0.0606$ — errors accumulate.)

Methods: [[Integrating Factor]], [[Euler's Method]], [[Order of Accuracy and Stability]]

## Problem 4
Packets arrive randomly at 2 per minute (Poisson process).

> [!success]- (a) Model
> $N_t$ = number of arrivals in $t$ minutes, $N_t\sim\text{Poisson}(\lambda=2t)$. Valid if arrivals are independent, occur one at a time, at a constant average rate (no clustering, no schedule).

> [!success]- (b) Exactly 4 in 3 minutes
> $\lambda=6$: $P(N_3=4)=\dfrac{e^{-6}6^4}{4!}=54e^{-6}\approx0.134$.

> [!success]- (c) At least 1 in 1 minute
> $\lambda=2$: $P(N_1\ge1)=1-e^{-2}\approx0.865$.

> [!success]- (d) Maximum switch-off time
> Need $P(N_t\ge1)\le0.05 \iff e^{-2t}\ge0.95 \iff t\le\dfrac{-\ln0.95}{2}=0.02565$ min $\approx1.54$ s.

Method: [[Poisson Distribution]]

## Problem 5
$f_T(t)=kt(6-t)$ for $0<t<6$, else 0 (years).

> [!success]- (a) $k$
> $\displaystyle\int_0^6k(6t-t^2)dt=k\left[3t^2-\tfrac{t^3}3\right]_0^6=k(108-72)=36k=1 \Rightarrow k=\tfrac1{36}.$

> [!success]- (b) Mean
> $f$ is symmetric about $t=3$, so $E[T]=3$. Directly: $\tfrac1{36}\int_0^6(6t^2-t^3)dt=\tfrac1{36}(432-324)=3$ years.

> [!success]- (c) $P(T<2)$
> $\tfrac1{36}\left[3t^2-\tfrac{t^3}3\right]_0^2=\tfrac1{36}\left(12-\tfrac83\right)=\tfrac{28}{108}=\tfrac7{27}\approx0.259$.

> [!success]- (d) CDF and median
> $$F_T(t)=\begin{cases}0&t\le0\\ \dfrac{t^2}{12}-\dfrac{t^3}{108}&0<t<6\\ 1&t\ge6\end{cases}$$
> Median: $F(3)=\tfrac9{12}-\tfrac{27}{108}=0.75-0.25=0.5$ ⇒ median **3 years**. Unique because $F$ is continuous and strictly increasing on $(0,6)$ ($f>0$ there), so it takes the value $\tfrac12$ exactly once.

Method: [[Continuous Random Variables]]

## Another Problem 5 (note 11 Dec)
$f(t)=kt^{-3}$ for $t\ge1$, 0 for $t<1$.

> [!success]- (a) $k$
> $\int_1^\infty kt^{-3}dt=k\left[-\tfrac1{2t^2}\right]_1^\infty=\tfrac k2=1\Rightarrow k=2.$

> [!success]- (b) Mean time to failure
> $E[T]=\int_1^\infty t\cdot2t^{-3}dt=2\left[-\tfrac1t\right]_1^\infty=2$ years.

> [!success]- (c) Failure rate
> $R(t)=\int_t^\infty2x^{-3}dx=t^{-2}$ ($t\ge1$). $\phi(t)=\dfrac{f(t)}{R(t)}=\dfrac{2t^{-3}}{t^{-2}}=\dfrac2t$.

> [!success]- (d) Sketch
> $\phi(t)=2/t$ for $t\ge1$: starts at 2 and decreases towards 0 (hyperbola). Decreasing failure rate = early-life ("infant mortality") behaviour: the longer it survives, the less likely it is to fail. Compare the constant rate of the [[Exponential Distribution]].

Method: [[Reliability and Failure Rate]]
