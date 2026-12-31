---
tags: [exam, worked-solutions, fluids-y2]
---
# Fluids tutorials — worked solutions

← [[Fluids Exam Structure]] · Questions: [[Fluids Tutorial 1.pdf]] to [[Fluids Tutorial 6.pdf]] · Original answers: [[Fluids Tutorial Solutions.pdf]]

> [!info] How to use this
> Questions are paraphrased. Try each one, then unfold the solution. Unless given, $p_{atm}=10^5$ N/m² and $\rho_{air}=1.225$ kg/m³.

## Tutorial 1: statics

### 1.1 Density from pressure; pressure on a hill
(a) Pressure 3 m below an open surface is $1.2\times10^5$ N/m². Find the density. (b) Find the change in air pressure 200 m up, taking constant density.
> [!success]- Solution
> (a) $\rho=\dfrac{(1.2-1)\times10^5}{9.81\times3}=\boxed{680\text{ kg/m}^3}$
> (b) $\Delta p=-\rho gh=-1.225\times9.81\times200=\boxed{-2403\text{ N/m}^2}$
>
> Method: [[Hydrostatic Pressure]]

### 1.2 Reservoir valve
A circular valve 2 m in diameter sits in the side of a reservoir with its lowest point at the base. The outlet side has a gauge pressure of $9\times10^4$ N/m². At what water height does it open? What if a 500 kN force replaces the pressure?
> [!success]- Solution
> The valve centre is 1 m above the base, so the average water pressure on it is $\rho g(H-1)$.
> - Against pressure: $\rho g(H-1)=9\times10^4\Rightarrow H=9.17+1=\boxed{10.17\text{ m}}$
> - Against 500 kN: $\rho g(H-1)\cdot\pi(1)^2=5\times10^5\Rightarrow H=16.22+1=\boxed{17.2\text{ m}}$
>
> Method: [[Forces on Submerged Surfaces]]

### 1.3 Tank with oil on water
0.5 m of oil (500 kg/m³) lies on 1 m of water. Find the force on 1 m width of wall due to the fluids.
> [!success]- Solution
> Gauge pressure: 0 at the top, $500\times9.81\times0.5=2453$ Pa at the interface, $2453+9810=12\,263$ Pa at the base.
> - Oil: $\tfrac12(2453)(0.5)=613$ N
> - Water: $\tfrac12(2453+12\,263)(1)=7358$ N
> - Total $\boxed{7970\text{ N per metre width}}$
>
> The oil pressure carries on down into the water layer. Forgetting it is the usual mistake.

### 1.4 Altimeter
> [!success]- Solution
> Worked in full in [[Standard Atmosphere and Altimetry]]: true altitude $\approx\boxed{5186\text{ m}}$ and $\boxed{-14.5\text{ m}}$ after landing. The question sheet gives 5184 m, a rounding difference.

## Tutorial 2: Bernoulli, momentum, stream function

### 2.1 Mercury manometer
> [!success]- Solution
> Worked in [[Manometers]]: gauge $1.2\times10^5$, absolute $2.2\times10^5$ N/m², and 12.24 m with water.

### 2.2 Force on a 60° reducing bend
> [!success]- Solution
> Worked in [[Force-Momentum Equation]]: $\boxed{6466\text{ N at }17.4°}$ to the original flow direction.

### 2.3 Flow with $\psi=6x+3y$
> [!success]- Solution
> Worked in [[Stream Function]]: 6.71 m/s at $-63.4°$ to the $x$-axis, irrotational. The handwritten answer says $-63.14°$, which is a slip for $-63.43°$.

## Tutorial 3: potential flow, similarity, measurement

### 3.1 Cylinder with circulation
> [!success]- Solution
> Worked in [[Spinning Cylinder and Lift]]: $L=245$ N/m, stagnation points at $232.7°$ and $307.3°$.

### 3.2 Half body
> [!success]- Solution
> Worked in [[Semi-Infinite Body]]: $t_{max}=3.33$ m and 1.67 m at the source.

### 3.3 Car model in water
> [!success]- Solution
> Worked in [[Dynamic Similarity]]: $\boxed{13.1\text{ m/s}}$.

### 3.4 Orifice plate
> [!success]- Solution
> Worked in [[Venturi and Orifice Meters]]: $\dot Q=0.357$ m³/s and $\bar U=7.66$ m/s downstream.

## Tutorial 4: governing equations

### 4.1 Which laws, and how many equations?
> [!success]- Solution
> Conservation of mass, momentum (Newton's second law) and energy (first law of thermodynamics). In 3D that is **5** scalar equations, because momentum has three components.
> See [[Governing Equations MOC]].

### 4.2 Steady/unsteady, inviscid/viscous, incompressible/compressible
> [!success]- Solution
> See the table in [[Flow Lines and Flow Types]].

### 4.3 Integral or differential form?
> [!success]- Solution
> They are **equivalent**. Each can be derived from the other with Gauss's theorem. See [[Conservation of Mass]].

### 4.4 Identify and explain the given equation
> [!success]- Solution
> It is the $x$-component of the incompressible Navier–Stokes equation. Left: density × (local + convective acceleration), the rate of change of momentum. Right: net pressure force and net viscous force. It covers unsteady, viscous flow, with gravity ignored. See [[Navier-Stokes Equations]].

## Tutorial 5: boundary layers

### 5.1 Meaning of $\delta^*$ and $\theta$
> [!success]- Solution
> They are the mass and momentum deficits as thicknesses. $\delta^*$ is always **smaller** than $\delta$, because $1-u/U_\infty<1$ inside the layer. See [[Displacement and Momentum Thickness]].

### 5.2 Why prefer a turbulent layer?
> [!success]- Solution
> It delays separation, and on a blunt body that saves more form drag than it adds in skin friction. Golf ball argument in [[Flow Separation]].

### 5.3 Trainer aircraft wing
> [!success]- Solution
> Worked in [[Flat Plate Boundary Layer]]: $\delta=1.76$ mm and 238 N for both sides.

### 5.4 $\delta^*/\delta$, $\theta/\delta$ and $H$ for two profiles
> [!success]- Solution
> Worked in [[Displacement and Momentum Thickness]]: $\tfrac13,\tfrac2{15},2.5$ and $\tfrac1{n+1},\tfrac n{(n+1)(n+2)},\tfrac{n+2}n$.

## Tutorial 6: compressible flow

### 6.1 What is compressible flow and why study it?
> [!success]- Solution
> Flow in which density changes are significant, roughly $M>0.3$. It governs high-speed aircraft, gas turbines, rocket nozzles and gas pipelines. See [[Compressible Flow Basics]].

### 6.2 Flow regimes
> [!success]- Solution
> They are set by the Mach number. Table in [[Flow Lines and Flow Types]].

### 6.3 Mach cone
> [!success]- Solution
> Worked in [[Speed of Sound and Mach Cone]]: $\boxed{669\text{ m/s}}$.

### 6.4 Choked flow
> [!success]- Solution
> The mass flow has reached its maximum because $M=1$ at the minimum area. In a converging–diverging nozzle this is at the throat. See [[Nozzles and Choked Flow]].

## Extra example: wind tunnel boundary layer
A working section is 5 m long, 1 m high and 2 m wide, with 40 m/s air ($\rho=1.2$, $\nu=1.45\times10^{-5}$ m²/s). The wall layers are turbulent and start effectively 0.3 m upstream. Find the shear force on the walls and the loss of effective area.
> [!success]- Solution
> The wall perimeter is 6 m, with $c_f=0.0595Re_x^{-1/5}$ and $\delta^*=0.0479x\,Re_x^{-1/5}$. The tutorial uses 0.0595; the formula sheet gives 0.0592.
> $$F=6\times\tfrac12\rho U^2\int_{0.3}^{5.3}c_f\,dx=\boxed{75\text{ N}}$$
> $\delta^*$ grows from 0.94 mm to 9.36 mm, an increase of 8.42 mm on every wall.
> Effective area $=(1-2\times0.00842)(2-2\times0.00842)=1.95$ m², a reduction of about $\boxed{2.5\%}$.
> The core flow speeds up and the pressure falls along the tunnel. Widening the section gradually prevents this.
