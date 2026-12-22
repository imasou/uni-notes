---
tags: [exam, worked-solutions, som-y2]
---
# Strength of Materials — mixed worked examples

← [[SoM Exam Structure]]

> [!info] How to use this
> These are the lecture examples, paraphrased and grouped for practice. Decide the method first, then unfold. The full working is in the linked note.

## Stress at a point

### 1. Concrete wall
$\sigma_x=0$, $\sigma_y=-8$, $\tau_{xy}=-3$ MPa. Find the principal stresses, their directions and the maximum shear stress.
> [!success]- Solution
> $\sigma_{1,2}=-4\pm5$, so $\boxed{1\text{ and }-9\text{ MPa}}$, with $\sigma_1$ at $-18.4°$ and $\tau_{max}=\boxed{5\text{ MPa}}$.
>
> Method: [[Principal Stresses]]

### 2. Rosette
A 45° rosette on steel ($E=200$ GPa, $\nu=0.3$) reads 520, 360, −80 µε. Find the principal strains and stresses.
> [!success]- Solution
> $\gamma_{xy}=280$, $\varepsilon_{1,2}=551,\,-111$ µε at 12.5°. $\sigma_1=\boxed{113.8}$, $\sigma_2=\boxed{11.9\text{ MPa}}$.
>
> Method: [[Strain Rosettes]]

### 3. Combined bending and shear
A cantilever 50 × 200 mm carries 160 kN at its free end. Find the principal stresses 750 mm from the load and 40 mm above the neutral axis.
> [!success]- Solution
> $\sigma_x=144$, $\tau=20.2$ MPa. $\sigma_{1,2}=\boxed{146.8,\ -2.8\text{ MPa}}$ at 7.8°.
>
> Method: [[Shear Stress in Beams]]

## Bars

### 4. Bolt and sleeve
A steel bolt (400 mm²) in an aluminium sleeve (600 mm²) is heated by 80 K. Find both stresses. $E=210$ and 73 GPa, $\alpha=12$ and $23\times10^{-6}$.
> [!success]- Solution
> $R=\boxed{25.3\text{ kN}}$. Bolt $\boxed{+63.3}$, sleeve $\boxed{-42.2\text{ MPa}}$.
>
> Method: [[Thermal Stress]]

### 5. Quarter turn of a nut
Bolt 150 mm² (200 GPa), tube 300 mm² (70 GPa), length 400 mm, pitch 1.5 mm.
> [!success]- Solution
> $F=\boxed{11.6\text{ kN}}$. Bolt $+77.2$, tube $-38.6$ MPa.
>
> Method: [[Misfits and Pre-stress]]

### 6. Three-bar limit load
Bars 25 mm square, $\sigma_Y=248$ MPa, outer bars at 45°. Find the first-yield and collapse loads.
> [!success]- Solution
> $P_Y=\boxed{264.6\text{ kN}}$, $P_{limit}=\boxed{374.2\text{ kN}}$.
>
> Method: [[Elastoplastic Bars]]

### 7. Pressure vessel strain
Closed cylinder $R_i=500$, $t=10$ mm, $p=2$ MPa, steel. Find the stresses and the increase in radius.
> [!success]- Solution
> 100 and 50 MPa, $\Delta R=\boxed{0.21\text{ mm}}$.
>
> Method: [[Thin-Walled Pressure Vessels]]

## Shafts

### 8. Three torques
$d=14$ mm, $G=80$ GPa, segments 0.5, 0.3 and 0.4 m with internal torques −200, −140 and +160 N m. Find the twist at the free end.
> [!success]- Solution
> $\varphi=\boxed{-0.259\text{ rad}}$, against the end torque.
>
> Method: [[Angle of Twist]]

### 9. Shaft fixed at both ends
50 mm solid over 900 mm, then a 50/30 mm tube over 400 mm. 2.5 kN m acts 500 mm from the solid end.
> [!success]- Solution
> $T_A=\boxed{1581}$, $T_B=\boxed{919\text{ N m}}$. Maximum stresses are 64.4, 37.5 and 43.0 MPa.
>
> Method: [[Statically Indeterminate Shafts]]

## Beams

### 10. Overhanging beam
Pin at 0, roller at 4 m, free end at 5 m. 10 kN/m over the first 2 m, 10 kN m anticlockwise at 3 m, 10 kN at the end. Find the peak moments.
> [!success]- Solution
> $\boxed{+11.25\text{ kN m}}$ at 1.5 m and $\boxed{-10\text{ kN m}}$ over the roller.
>
> Method: [[Shear Force and Bending Moment Diagrams]]

### 11. T-beam strength check
Inverted T, $I_z=14.72\times10^6$ mm⁴, $y_{max}=97.5$ mm, $\sigma_{allow}=120$ MPa, $M_{max}=9$ kN m.
> [!success]- Solution
> $\sigma_{max}=\boxed{59.6\text{ MPa}}$ and $M_{allow}=18.1$ kN m, so it is safe.
>
> Method: [[Bending Stress]]

### 12. Propped cantilever
Uniform load $w$, fixed at A, roller at B. Find the reactions.
> [!success]- Solution
> $R_B=\boxed{\tfrac38w\ell}$, $R_A=\boxed{\tfrac58w\ell}$, $\lvert M_A\rvert=\boxed{\tfrac18w\ell^2}$.
>
> Try it by superposition, then check with $\partial U/\partial R_B=0$. Method: [[Statically Indeterminate Beams]]

### 13. L-shaped bracket
20 mm steel rod, arms 300 and 200 mm at a right angle in a horizontal plane, 200 N down at the tip. Find the deflection and the peak stresses at the wall.
> [!success]- Solution
> $\delta=\boxed{3.40\text{ mm}}$ ([[Castigliano's Theorem]]).
> At the wall $M=60$ and $T=40$ N m: $\sigma=\dfrac{32M}{\pi d^3}=76.4$, $\ \tau=\dfrac{16T}{\pi d^3}=25.5$ MPa.
> $\sigma_{1,2}=38.2\pm45.9=\boxed{84.1,\ -7.7\text{ MPa}}$.

## Columns

### 14. Guyed post
40/30 mm steel tube, 2.1 m, fixed base, cables to 2.0 m either side, $n=3$. Find the allowable cable tension.
> [!success]- Solution
> $P_{cr}=76.9$ kN, $T=\boxed{17.7\text{ kN}}$. $\lambda=118.8>\lambda_0$, so Euler is valid.
>
> Method: [[Buckling Length and End Conditions]]

### 15. Heated bar
20 × 45 mm steel bar pinned between rigid walls. Find the highest temperature rise for elastic buckling, with $\sigma_p=200$ MPa.
> [!success]- Solution
> $\Delta T=\dfrac{\sigma_p}{E\alpha}=\boxed{80.9\text{ K}}$. For any given length, $\Delta T_{cr}=\pi^2/(\alpha\lambda^2)$.
>
> Method: [[Buckling Design]]
