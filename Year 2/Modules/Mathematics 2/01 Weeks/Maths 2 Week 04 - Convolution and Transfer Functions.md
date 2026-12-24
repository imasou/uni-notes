---
tags: [week, maths2-y2, laplace, signals]
week: 4
dates: 2026-10-22 – 2026-10-23
---
# Maths 2 Week 04 — Convolution and transfer functions

← [[Maths 2 Week 03 - Laplace for ODEs and Systems]] · Next → [[Maths 2 Week 05 - Numerical Methods]]

## Lectures
| Lecture | Content | Slides |
|---|---|---|
| L10 (Thu 22 Oct) | Convolution integral · graphical "flip and slide" · $f*g=g*f$ · convolution with $\delta$ · sampling, aliasing (wagon wheel, news-reader's sweater) · link to CNNs/transformers | [[Week_4_L10_slides_20261022-ipad.pdf]] |
| L11 (Fri 23 Oct) | Convolution theorem · impulse response · transfer function $\tilde h(s)$ | [[Week_4_L11_slides20261023-ipad.pdf]] |
| L12 (Fri 23 Oct) | Transfer functions and linear systems · systems in series (block diagrams) | [[Week_4_L12_slides_20261023_ipad.pdf]] |

## Topics covered
- [[Convolution]] — definition, graphical meaning, worked example $t*t^2=t^4/12$
- [[Sampling and Aliasing]] — delta trains replicate spectra; Nyquist $f_s>2f_{max}$
- [[Transfer Functions]] — $\tilde h(s)=\tilde y(s)/\tilde f(s)$, impulse response, series systems

## Key takeaways
> [!summary]
> - $(f*g)(t)=\int_0^t f(t-x)g(x)\,dx$ and $\mathcal{L}\{f*g\}=F(s)G(s)$.
> - $\delta * f = f$ ($\delta$ is the identity); $\delta(t-t_1)*f = f(t-t_1)$ (shift/replicate).
> - Output $y(t) = h(t) * f(t)$ where $h$ is the impulse response, $\tilde h(s)$ the transfer function (zero ICs).
