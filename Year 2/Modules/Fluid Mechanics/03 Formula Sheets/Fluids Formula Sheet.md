---
tags: [formula-sheet, exam, fluids-y2]
---
# Fluids formula sheet

← [[00 Fluids Home]] · Original: [[Fluids Useful Formulae.pdf]] · Symbols: [[Fluids Nomenclature.pdf]]

> [!warning] Not provided in the exam
> No formula sheet is given. Only special formulae needed for a particular paper are printed on its last page, and those change each year. Learn the rows marked ★.

## Statics
| ★ | Formula | Note |
|---|---|---|
| ★ | $p=\rho RT$, $\ \tau=\mu\,du/dy$, $\ \nu=\mu/\rho$ | [[Fluid Properties]] |
| ★ | $dp/dz=-\rho g$, $\ p+\rho gz=$ const | [[Hydrostatic Pressure]] |
| ★ | $p_{abs}=p_{ref}+\rho_mgh$ | [[Manometers]] |
| | $\dfrac{P}{P_{SL}}=\left(1-\dfrac{Lz}{T_{SL}}\right)^{g/LR}$ | [[Standard Atmosphere and Altimetry]] |

## Inviscid flow
| ★ | Formula | Note |
|---|---|---|
| ★ | $\dot m=\rho AU$ | [[Continuity Equation]] |
| ★ | $p+\frac12\rho U^2+\rho gz=$ const | [[Bernoulli's Equation]] |
| ★ | $\sum F=\dot m(U_{out}-U_{in})$ | [[Force-Momentum Equation]] |
| ★ | $U=\sqrt{2\rho_mg\Delta h/\rho}$ | [[Pitot-Static Tube]] |
| | $U_1=\sqrt{\dfrac{2(p_1-p_2)/\rho}{(A_1/A_2)^2-1}}$, $\ \dot Q=C_dU_1A_1$ | [[Venturi and Orifice Meters]] |

## Potential flow
| ★ | Formula | Note |
|---|---|---|
| ★ | $u=\psi_y,\ v=-\psi_x$; $\ u=\phi_x,\ v=\phi_y$ | [[Stream Function]], [[Velocity Potential]] |
| ★ | $\omega=v_x-u_y$ | [[Circulation and Vorticity]] |
| | Source $\psi=\dfrac{q\theta}{2\pi}$, vortex $\psi=-\dfrac\Gamma{2\pi}\ln\dfrac r{r_0}$, doublet $\psi=-\dfrac{C\sin\theta}{2\pi r}$ | [[Elementary Flows]] |
| | $x_s=-\dfrac q{2\pi U}$, $\ t_{max}=\dfrac qU$ | [[Semi-Infinite Body]] |
| | $R^2=\dfrac C{2\pi U}$, $\ v_t=-2U\sin\theta$, $\ C_p=1-4\sin^2\theta$ | [[Flow over a Cylinder]] |
| ★ | $L=-\rho U\Gamma$ | [[Spinning Cylinder and Lift]] |

## Similarity and governing equations
| ★ | Formula | Note |
|---|---|---|
| ★ | $k=n-j$ | [[Dimensional Analysis]] |
| ★ | $Re=\rho UL/\mu$, $\ M=U/a$ | [[Dynamic Similarity]] |
| ★ | $\dfrac{\partial\rho}{\partial t}+\nabla\cdot(\rho\mathbf V)=0$ | [[Conservation of Mass]] |
| ★ | $\rho\dfrac{Du}{Dt}=-\dfrac{\partial p}{\partial x}+\mu\nabla^2u$ | [[Navier-Stokes Equations]] |

## Boundary layers and viscous flow
| ★ | Formula | Note |
|---|---|---|
| ★ | $c_f=\dfrac{\tau_w}{\frac12\rho U^2}$ | [[Boundary Layer Basics]] |
| ★ | $\delta^*=\int(1-\frac u{U_\infty})dy$, $\ \theta=\int\frac u{U_\infty}(1-\frac u{U_\infty})dy$, $\ H=\delta^*/\theta$ | [[Displacement and Momentum Thickness]] |
| | Laminar plate: $\delta=\dfrac{5x}{\sqrt{Re_x}}$, $\ c_f=\dfrac{0.664}{\sqrt{Re_x}}$, $\ C_D=\dfrac{1.328}{\sqrt{Re_l}}$ | [[Flat Plate Boundary Layer]] |
| | Turbulent plate: $\delta=\dfrac{0.37x}{Re_x^{1/5}}$, $\ c_f=\dfrac{0.0592}{Re_x^{1/5}}$ | [[Flat Plate Boundary Layer]] |
| | $u=\dfrac V{2h}(y+h)$ | [[Couette Flow]] |
| | $u=\dfrac1{2\mu}\dfrac{dp}{dx}(y^2-h^2)$ | [[Plane Poiseuille Flow]] |
| | $v_x=-\dfrac1{4\mu}\dfrac{dp}{dx}(R^2-r^2)$ | [[Hagen-Poiseuille Flow]] |

## Compressible flow
| ★ | Formula | Note |
|---|---|---|
| ★ | $a=\sqrt{\gamma RT}$, $\ \sin\theta=1/M$ | [[Speed of Sound and Mach Cone]] |
| | $\dfrac\gamma{\gamma-1}\dfrac p\rho+\dfrac{V^2}2=$ const | [[Compressible Flow Basics]] |
| | $\dfrac{T_0}T=1+\dfrac{\gamma-1}2M^2$, $\ \dfrac{p_0}p=\left(\dfrac{T_0}T\right)^{\gamma/(\gamma-1)}$ | [[Isentropic Relations]] |
| | $\dfrac{dA}A=(M^2-1)\dfrac{dV}V$ | [[Nozzles and Choked Flow]] |

## Constants
| Quantity | Value |
|---|---|
| $g$ | 9.81 m/s² |
| $R$ (air), $\gamma$ (air) | 287 J/(kg K), 1.4 |
| ISA sea level | 101 325 Pa, 288.15 K, 1.225 kg/m³ |
| ISA lapse rate | 6.5 K/km to 11 km |
| Mercury | specific gravity 13.6 |
| 0 °C | 273.15 K |

The stars are a revision suggestion, not an official list.
