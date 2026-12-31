---
tags: [som, torsion, method, exam]
week: 5
aliases: [Polar moment of inertia, Torsion formula]
---
# Torsion shear stress

Part of [[Torsion MOC]] · [[SoM Week 05 - Limit Load, Vessels and Torsion]] · L14

> [!key] Results
> $$\gamma=\rho\theta,\qquad\tau=\frac{T\rho}{I_p},\qquad\tau_{max}=\frac{Tr}{I_p}=\frac{16T}{\pi d^3}\ \text{(solid)}$$
> $$I_p=\frac{\pi d^4}{32}\ \text{(solid)},\qquad I_p=\frac{\pi(d_2^4-d_1^4)}{32}\ \text{(hollow)}$$

$\tau$ is zero at the centre and largest at the surface. Material near the axis does little work, so hollow shafts are more efficient for their weight.

**Derivation:** sections rotate rigidly, so $\gamma=\rho\,d\varphi/dx=\rho\theta$. Hooke: $\tau=G\rho\theta$. Equilibrium: $T=\int\rho\tau\,dA=G\theta I_p$. Eliminate $G\theta$.

## Stresses at 45°
The surface is in **pure shear**, so at ±45° to the axis
$$\sigma_1=\tau,\qquad\sigma_2=-\tau,\qquad\varepsilon_1=-\varepsilon_2=\frac\gamma2$$

| Material | Weak in | Fracture surface |
|---|---|---|
| Ductile (mild steel) | shear | flat, across the shaft |
| Brittle (chalk, cast iron) | tension | 45° helix |

> [!example] Aluminium tube
> 80/60 mm, $T=4$ kN m, $G=27$ GPa.
> $I_p=2.749\times10^6$ mm⁴, $\tau_{max}=\dfrac{4\times10^6\times40}{2.749\times10^6}=\boxed{58.2\text{ MPa}}$.
> Largest tension and compression: $\boxed{\pm58.2\text{ MPa}}$ at 45°.
> $\gamma=\dfrac{58.2}{27\,000}=\boxed{2.16\times10^{-3}}$, $\ \varepsilon_{max}=\boxed{1.08\times10^{-3}}$.

Related: [[Angle of Twist]], [[Hooke's Law for Plane Stress]] (pure shear)
