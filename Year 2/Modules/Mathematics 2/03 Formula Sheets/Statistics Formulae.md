---
tags: [formula-sheet, statistics, exam, maths2-y2]
---
# Statistical formulae (exam sheet)

Part of [[Maths 2 Formula Sheet]] · original [[StatsFormulae.pdf]]

1. **Binomial** $B(n,p)$: $P(X=k)=\binom nk p^k(1-p)^{n-k}$, $k=0,\dots,n$; mean $np$, variance $np(1-p)$. → [[Binomial Distribution]]
2. **Poisson** $\lambda$: $P(Y=k)=\dfrac{e^{-\lambda}\lambda^k}{k!}$, $k=0,1,2,\dots$; mean $\lambda$, variance $\lambda$. → [[Poisson Distribution]]
3. **Sample** $x_1,\dots,x_n$: $\bar x=\sum x_i/n$, $s^2=\dfrac{\sum(x_i-\bar x)^2}{n-1}=\dfrac{\sum x_i^2-n\bar x^2}{n-1}$. → [[Descriptive Statistics]]
4. **Frequencies** $f_1,\dots,f_m$ for $x_1,\dots,x_m$: $\bar x=\dfrac{\sum f_ix_i}{n}$, $s^2=\dfrac{\sum f_i(x_i-\bar x)^2}{n-1}=\dfrac{\sum f_ix_i^2-n\bar x^2}{n-1}$.
5. **Normal sample** $X_1,\dots,X_n\sim N(\mu,\sigma^2)$: $\dfrac{\bar X-\mu}{\sqrt{\sigma^2/n}}\sim N(0,1)$ and $\dfrac{\bar X-\mu}{\sqrt{s^2/n}}\sim t_{n-1}$. → [[Confidence Intervals]]
6. $X\sim B(n,p)$, $n$ large, $np$ not near 0 or $n$: $X/n\approx N\big(p,\ p(1-p)/n\big)$. → [[Central Limit Theorem and Normal Approximations]]
7. **Linear regression** $y_i=a+bx_i+e_i$, $e_i\sim N(0,\sigma^2)$ independent:
   - $S_{xx}=\sum x_i^2-\dfrac{(\sum x_i)^2}{n}$, $S_{yy}=\sum y_i^2-\dfrac{(\sum y_i)^2}{n}$, $S_{xy}=\sum x_iy_i-\dfrac{\sum x_i\sum y_i}{n}$
   - $\hat b=S_{xy}/S_{xx}$, $\hat a=\bar y-\hat b\bar x$, $\hat\sigma^2=\dfrac{S_{yy}-\hat bS_{xy}}{n-2}$
   - $\dfrac{\hat b-b}{\sqrt{\hat\sigma^2/S_{xx}}}\sim t_{n-2}$
   - Mean response at $x_0$: $\hat y_0\pm t_{n-2}\sqrt{\hat\sigma^2\left(\tfrac1n+\tfrac{(x_0-\bar x)^2}{S_{xx}}\right)}$; single response: $\hat y_0\pm t_{n-2}\sqrt{\hat\sigma^2\left(1+\tfrac1n+\tfrac{(x_0-\bar x)^2}{S_{xx}}\right)}$
   - Correlation $r=\dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$

> [!note]
> Regression (item 7) is on the sheet but wasn't covered in this year's lectures (Weeks 7–11).
