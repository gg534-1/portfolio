---
layout: project
title: Designing a Pedestrian Truss Bridge
description: MAE 2020 Capstone
featured: false   # change to true to always show this project on your home page
image: /assets/images/real_pratt_bridge.jpg
imagealt: A Pratt truss bridge over a dried up lake
---

## Problem statement:

The Ithaca community is planning to construct a lightweight pedestrian bridge across a
narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.

## Research and Assumptions

To begin my design process, I made a set of assumptions (with listed rationale) and did some basic research into types of bridges and potential materials to examine.

Here is the running list of assumptions:
1. Use ideal truss analysis (given in problem statement)
    - Self weight in members will be calculated with the total weight (area x length x density) that will be distributed equally over the two ends to ensure the member stays in pure tension or compression (Done in class, acts as a fair approximation)
    - Purely two force members will be used, connected via ideal pins
    - Bending deformation is not considered
    - Uniform distribution as detailed in the problem will be simplified to point loads
2. Buckling will not be analyzed (via instructor's words)
    - I may use buckling to provide a reasonability check for my design, but it will not be a main consideration
3. I will assume the floor of the bridge distributes the weight equally between the two sides of the bridge. This assumes the depth axis of the bridge will not be the mode of failure
    - This assumption is in line with keeping the truss designs "planar" which is the wording of the problem statement
4. All members are rigid and straight (via problem statement)
5. Heat strain and other environmental factors will not be considered

In terms of material, I looked at a few options: 
- Steel
    - Best structural material, but extremely heavy (optimizing for weight rules this out)
- Wood
    - Wears out over time and requires more material to achieve the same support
- Fiber Reinforced Polymer (FRP)
    - Lightweight and well-rated for environmental conditions, but low elastic modulus
- Aluminum
    - My overall choice for best material for a safe and strong material that can handle the outdoors and is lightweight. Material properties also listed in textbook (Beer 3rd Edition 2020)

From the book's short aluminum alloy list, I ended up choosing **Alloy 6061-T6** as it had a relatively good density to elastic modulus ratio. Upon looking up what the alloy is used for, it's listed as having "solid strength" and used in "lightweight construction". While I may be forced to switch materials, this seems like a very solid starting choice.

| Material Property | Alloy 6061-T6 |
| Density (kg/$$m^3$$) | 2710 |
| Yield Stress (tension/compression, MPa) | 240 |
| Elastic Modulus (GPa) | 70 |

![Types of truss bridges]({{ "/assets/images/types-of-truss-bridges.jpg" | relative_url }}){: .inline-image-c style="width: 800px"}
*Reference image for truss inspiration*

## Design Requirements as given

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

![Simple Truss Sketch]({{ "/assets/images/simple_truss_sketch.jpg" | relative_url }}){: .inline-image-c style="width: 800px"}
*First design inspired by Pratt truss structure*

![Bridge Visualization]({{ "/assets/images/bridge_visual.jpg" | relative_url }}){: .inline-image-c style="width: 800px"}
*Visual for the potential bridge*

## Plan 

To find design factors and verify that $$\eta$$ is observed:
1. Draw and analyze FBDs (due to symmetry, I will only consider the left side)
2. Relate all internal forces via known uniform load and self-weight
3. Use unit-load method (or Principle of Virtual Work) to create an equation for deflection
4. Find cross sectional area, respective tensions
5. Choose a cross section geometry
6. Verify yield stresses and factor of safety have been observed
7. If not, iterate and start the process over with variables changed

## Solving

For this analysis, I chose to simplify it and make all members out of the same material and with the same cross sectional area. In my FBDs, because I have two lenghths of beams ($$3\sqrt{2}\text{ and }3$$), I have two weights that are related via mass calculations.

$$w_1=gA_{\perp}L_{short}\rho\text{ and }w_2=gA_{\perp}L_{long}\rho$$

$$w_1=\sqrt{2}w_2$$

![FBD Calculation]({{ "/assets/images/FBDs.jpg" | relative_url }}){: .inline-image-c style="width: 800px"}

The results of these calculations are neatly described in this table*:

| Real Forces $$N_r$$ | Value | Sense |
| $$T_{AB}$$ | -6.36kN-8.66$$w_1$$ | C |
| $$T_{AC}$$ | 4.5kN+6.12$$w_1$$ | T |
| $$T_{BC}$$ | 3kN+1.5$$w_1$$ | T |
| $$T_{BD}$$ | -6kN-8.33$$w_1$$ | C |
| $$T_{BE}$$ | 2.12kN+3.12$$w_1$$ | T |
| $$T_{CE}$$ | 4.5kN+6.12$$w_1$$ | T |
| $$T_{DE}$$ | -1.5$$w_1$$ | C |

*Only half of the truss is represented here as the design is symmetrical about a vertical line

For a sanity check, I used John Hopkins' Truss Simulator (https://ei.jhu.edu/truss-simulator/) to check the senses and relative magnitudes. I only modeled the uniform distribution, which is why the middle-vertical member (DE) is a 0 force member in the simulation, but that difference is accounted for.

![FBD Calculation]({{ "/assets/images/truss_simple_loading.jpeg" | relative_url }}){: .inline-image-l style="width: 290px"}

![FBD Calculation]({{ "/assets/images/simulation_result.png" | relative_url }}){: .inline-image-r style="width: 275px"}

Now, using the unit-load method of calculating deflections:

$$\delta=\Sigma\frac{N_{r}uL}{A_{\perp}E}$$

$$ \delta $$: Deflection at target joint

$$N_r$$: Real internal load

u: Internal load with unit force applied at target joint

L: Length of member

$$A_{\perp}$$: Cross sectional area of the member

E: Elastic modulus

I will be applied the unit load on the bottom-middle joint, due to the problem wording the 25mm in the design restrictions as "maximum deflection". The location of maximum deflection is intuitively going to be in the middle of the truss. For this calculation, I will save time and use the simulation previously mentioned.

![Unit-load simulation result]({{ "/assets/images/unit-load-sim.png" | relative_url }}){: .inline-image-c style="width: 800px"}

With this information, the following table can be populated:

| Member | $$N_r$$ | u | L (m) | $$N_ruL$$ (Nm) |
| AB,FH | -6.36kN-8.66$$w_1$$ | -0.71 | $$3\sqrt{2}$$ | 19.09kNm+25.98$$w_1$$m |
| AC,GH | 4.5kN+6.12$$w_1$$ | 0.5 | 3 | 6.75kNm+9.18$$w_1$$m |
| BC,FG | 3kN+1.5$$w_1$$ | 0 | 3 | 0 |
| BD,DF | -6kN-8.33$$w_1$$ | -1 | 3 | 18kNm+25$$w_1$$m |
| BE,EF | 2.12kN+3.12$$w_1$$ | 0.71 | $$3\sqrt{2}$$ | 6.36kNm+9.37$$w_1$$m |
| CE,EG | 4.5kN+6.12$$w_1$$ | 0.5 | 3 | 6.75kNm+9.18$$w_1$$m |
| DE | -1.5$$w_1$$ | 0 | 3 | 0 |

Summing the numerators for the formula: $$113.9kNm+157.4w_1$$
Plugging into the re-written deflection formula with $$w_1$$ definition:

$$w_1=\rho{}AL_1$$

$$A_{\perp{}}=\frac{\Sigma{NuL}}{\delta{}E}$$

Then after a lot of algebra and using values for the material as noted above, the equation simplifies to

$$A_{\perp{}}=\frac{113.9\text{kNm}}{\delta{}E-157.4g\rho{}L_1}=6.556\cdot{10^{-5}}\text{ m}^2=65.56\text{ mm}^2$$

Since the second moment of area is not really used in this analysis, the cross section geometry shouldn't have much affect. Thus, I will use the simplest option, a solid rod. If $$A=\pi{}r^2$$, then

$$r=\sqrt{\frac{A_{\perp{}}}{\pi{}}}=4.57\text{ mm}$$

## Results Analysis

In order to verify that this cross sectional area meets the design requirements, I have to check it against yield stresses now that I know all of the variables.

$$w_1=\rho{}gA_{\perp}L_1=5.23\text{ N}$$

Since yield stress for aluminum 6061-T6 is the same in both tension and compression, all I have to do is check the member with the highest magnitude of stress. AB (and by symmetry FH) is very clearly our best candidate here. Using the simple formula for stress:

$$\sigma{}=\frac{N}{A}=\frac{-6.36\text{ kN}-8.66w_1}{A}=\frac{6405.31\text{ N}}{6.56\cdot{}10^{-5}\text{ m}^2}\approx{}97.64\text{ MPa}$$

$$\frac{\sigma{}_y}{2}=120\text{ MPa}$$

$$\sigma{}=97.64\text{ MPa}<\sigma{}_y=120\text{ MPa}$$

$$\eta{}\approx{}2.46$$ at its worst in this design. Thus, it meets the required factor of safety, as all the rest of the loads are below this member in magnitude.

## Weight considerations and optimization

This design features nine 3m members and four ~4.24m members on each side. This means that the overall weight is given by:

$$w_{tot}=18w_1+8w_2=\rho{}A_{\perp{}}(18L_1+8L_2)=15.63\text{ kg}$$

Upon further research, 15.63kg for a 12m foot bridge is incredibly light. This weight discrepancy makes sense though, as the floor and connecting members between the two truss sides were ignored.

For optimization, I would look into potentially removing a few of the vertical beams (for lowering weight) or strategically adding some members to lighten the load on AB and FH (to lower the stress). While buckling and bending were not considered, if there was a problem with those deformations, switching materials or, more easily, making the tube hollow (to increase I). 


AI Use Statement: AI was used to confirm my plan for solving this problem. I also used it to confirm the reasonability of my results. No idea generation, code writing, or image generation was used for this project, and all written explanations are my own.