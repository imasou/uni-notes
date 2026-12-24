---
tags: [maths2, probability, formula]
week: 8
aliases: [Variance, Standard deviation, Mean, Expected value]
---
# Expectation and variance

Part of [[Probability MOC]] · [[Maths 2 Week 08 - Random Variables]] (L22)

## Linearity — means always add
$$E[f(X)+g(X)]=E[f(X)]+E[g(X)],\qquad E[aX+bY]=a\mu_X+b\mu_Y$$
(for any $X,Y$, discrete or continuous, dependent or not).

## Product of independent RVs
$$X,Y \text{ independent} \Rightarrow E[XY]=E[X]\,E[Y]$$
Two dice: $E[\text{product}]=3.5^2=12.25$. Not true in general without independence.

## Variance
$$\sigma^2=\operatorname{Var}(X)=E\big[(X-\mu)^2\big]=E[X^2]-\mu^2$$
The second form is easier by hand (less numerically stable on computers). Standard deviation $\sigma=\sqrt{\operatorname{Var}}$, same units as $X$.

**Die**: $E[X^2]=\tfrac{91}6$, $\sigma^2=\tfrac{91}6-3.5^2=\tfrac{35}{12}\approx2.92$, $\sigma\approx1.71$.

Also $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.

## Variances add (independent or uncorrelated)
$$\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)+2\underbrace{E[(X-\mu_X)(Y-\mu_Y)]}_{=0\text{ if uncorrelated}}$$
$$\operatorname{Var}(X-Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)\quad(\text{still plus!})$$

### Plane passengers
Weights: $\mu=72.4$ kg, $\sigma=15$ kg; 200 passengers.
- Mean total: $200\times72.4=14\,480$ kg
- Variance: $200\times15^2=45\,000$ ⇒ SD $\approx212$ kg

Note SD grows like $\sqrt n$, not $n$.

## Continuous versions
$E[X]=\int xf(x)\,dx$, $\operatorname{Var}=\int x^2f(x)\,dx-\mu^2$ — see [[Continuous Random Variables]].
