---
tags: [moc, laplace, maths2-y2]
---
# Laplace transforms — map of content

← [[00 Mathematics 2 Home]]

Weeks: [[Maths 2 Week 02 - Laplace Transform]] · [[Maths 2 Week 03 - Laplace for ODEs and Systems]] · [[Maths 2 Week 04 - Convolution and Transfer Functions]]
HELM 20.1–20.6: [[20_1_causal_functions.pdf]] · [[20_2_laplce_transfrm_n_inverse.pdf]] · [[20_3_frthr_laplce_trnsforms.pdf]] · [[20_4_solving_diffrntl_equatins.pdf]] · [[20_5_convolution_theorem.pdf]] · [[20_6_transfer_functions.pdf]]

## Building blocks
- [[Heaviside Step Function]] — causal functions, switching on/off
- [[Dirac Delta Function]] — impulses
- [[Laplace Transform]] — definition, table, shift theorems, inverse
- [[Partial Fractions]] — the algebra behind every inverse

## Using it
- [[Solving ODEs with Laplace]]
- [[Systems of ODEs]]
- [[Convolution]] → [[Transfer Functions]]
- [[Sampling and Aliasing]]

## The pipeline
```mermaid
flowchart LR
  A["ODE in t + ICs"] -->|"take L"| B["algebraic eqn in s"]
  B -->|"solve for Y(s)"| C["Y(s)"]
  C -->|"partial fractions"| D["sum of table entries"]
  D -->|"invert L"| E["y(t) u(t)"]
```
Formula sheet: [[Laplace and PI Tables]]
