---
tags: [fluids, boundary-layers, exam]
week: 9
aliases: [Separation, Adverse pressure gradient, Golf ball]
---
# Flow separation

Part of [[Boundary Layers MOC]] · [[Fluids Week 09 - Transition, Drag and Viscous Flows]] · L18

> [!key] Pressure gradient decides
> - $\dfrac{dp}{dx}<0$ (**favourable**): the flow accelerates and stays attached.
> - $\dfrac{dp}{dx}=0$ (flat plate): no acceleration and no separation.
> - $\dfrac{dp}{dx}>0$ (**adverse**): the flow slows. The slow fluid near the wall may stop and reverse, and the layer separates.

At the separation point $\left.\dfrac{du}{dy}\right|_{wall}=0$, so $\tau_w=0$. Beyond it the flow near the wall runs backwards. An adverse gradient is necessary for separation but does not guarantee it.

## Consequences
- A wide low-pressure wake, so form drag rises.
- On a wing: loss of lift (stall).
- A separated laminar layer can become turbulent and reattach, leaving a separation bubble.

## Why golf balls have dimples
1. A blunt body's drag is mostly form drag, not skin friction.
2. Dimples trip the boundary layer from laminar to turbulent.
3. Turbulent mixing brings momentum to the wall, so the layer survives the adverse gradient for longer and separates further back.
4. The wake is narrower. The fall in form drag is much larger than the rise in skin friction.

For a sphere $C_D$ drops from about 0.4 to about 0.1 once $Re$ passes roughly $3\times10^5$. Cricket ball seams and roughened javelin tails use the same effect.

Related: [[Laminar, Turbulent and Transition]], [[Flow over a Cylinder]], [[Venturi and Orifice Meters]]
