---
layout: project
title: Converting Refrigerants in an Automobile A/C
description: MAE 2210 Capstone
featured: false   # change to true to always show this project on your home page
image: /assets/images/air-conditioning.jpg
imagealt: placeholder
---

## Problem statement:

An automobile's air conditioning system needs to be redesigned with a new working fluid (R-134a to R-1234yf), and the changes need to be documented before addressing hardware. The new air conditioning system must remove heat at the same rate ($$\dot{Q}_{removed,134}=\dot{Q}_{removed,yf}=6.5\text{kW}$$) as the old system and use the same evaporator temperature ($$T_{e,134}=T_{e,yf}=5^\circ\text{C}$$).

The basic refridgeration system is modeled as such:

Evaporator -1-> Compressor -2-> Condenser -3-> Expansion Value -4-> Evaporator

The following assumptions were made for this project (as instructed):

1. The cycle operates at steady state
2. There is no pressure loss in the lines, evaporator, or condenser
3. Changes in potential and kinetic energy are neglibile
4. Saturated vapor enters the compressor and saturated liquid leaves the condenser
5. The expansion valve is isenthalpic
6. The isentropic efficiency ($$\eta$$) of the compressor for both fluids is 75%
7. State 4 for R-134a is a two-phase mixture at $$x_4=0.329$$

To answer this problem, I will use the given R-1234yf property charts and present two tables: the state table for the new fluid and a comparison table between the two refrigerants' performance measures.

| State | Description | P (bar) | T (°C) | h (kJ/kg) |
|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.52 |
| 2s | Isentropic compressor outlet | 13.02 | - | 388.578 |
| 2 | Real compressor oulet | 13.02 | - | 395.931 |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 |
| 4 | Expansion-valve outlet | 3.73 | - | 269.85 |

Special values for state 1: $$s_1=s_g(5^\circ\text{C})=1.5987\text{ kJ/(kgK)}$$ and $$v_1=v_g(5^\circ\text{C})=0.0482\ \text{m}^3/\text{kg}$$

### Temperatures

Temperatures were all given and assumed constant throughout the refridgerant switch (via problem statement).

### Pressures

State 1 values (P,h,s,v) found on the provided table for saturated R-1234yf at $$5^\circ\text{C}$$. Since state 1 is stated to be a saturated vapor, gas values could be used and no quality nor interpolation was necessary.

Since state 1 is a saturated vapor and $$P_{sat}(5^\circ\text{C})=3.73\text{ bar}$$ and state 3 is a saturated liquid at $$50^\circ\text{C}$$ ($$\Delta{P}=0$$ over evaporator and condenser) $$P_{sat}(50^\circ\text{C})=13.02\text{ bar}$$ These two give pressures for all states, as assumption #2 simplifies pressure changes in the system.

### Enthalpies

To find the enthalpy after the compressor ($$h_2$$), I first found the enthalpy if I assumed process isentropic ($$h_{2s}$$), then I applied the formula: $$\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1}$$ to find the actual enthalpy.

Using the assumption that $$s_1=s_{2s}$$, and $$s_1=1.5987\text{ kJ/(kgK)}$$, I could use the known pressure at state 2 ($$P_2=P_3=13.02\text{ bar}$$) to interpolate for the enthalpy using the following formula and data table snapshots. $$y=y_1+x(y_2-y_1)$$

| Pressure (bar) | $$s_f$$ (kJ/(kg·K)) | $$s_g$$ (kJ/(kg·K)) | $$h_f$$ (kJ/kg) | $$h_g$$ (kJ/kg) |
|---|---|---|---|---|
| 13 | 1.2309 | 1.6092 | 269.7534 | 391.9461 |
| 13.2 | 1.2338 | 1.6093 | 270.7084 | 392.2233 |

Interpolating for all values at 13.02 bar yields:

| Pressure (bar) | $$s_f$$ (kJ/(kg·K)) | $$s_g$$ (kJ/(kg·K)) | $$h_f$$ (kJ/kg) | $$h_g$$ (kJ/kg) |
|---|---|---|---|---|
| 13.02 | 1.23119 | 1.60921 | 269.8427 | 391.97382 |

Using $$s_2=1.5987\text{ kJ/(kgK)}$$ in interpolatation to get $$h_{2s}=388.578\text{ kJ/kg}$$ (Still within the saturated mixture range for this pressure). Now, using the isentropic compressor efficiency formula for $$h_2$$, $$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c}=395.931 \text{kJ/kg}$$

Finally, $$h_3$$ is given by the enthalpy value for saturated liquid at $$50^\circ\text{C}$$, $$h_f(50^\circ\text{C})=269.85 \text{ kJ/kg}$$ and $$h_3=h_4$$ across the expansion valve.

## Results Comparison

| Quantity | R-134a | R-1234yf |
|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.73 |
| Condenser pressure (bar) | 13.189 | 13.02 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.931 |
| Compressor power (kW) | 1.79 | 1.978 |
| Cooling COP | 3.63 | 3.287 |
| Condenser heat rejection (kW) | 8.29 | 8.478 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.667 |
| Compressor pressure ratio | 3.64 | 3.491 |

I used the following formulas with the found values for tabulation.

### Refrigeration Effect

$$q_e=h_1-h_4=366.52-269.85\approx96.67\text{ kJ/kg}$$

### Refrigerant Mass Flow Rate

$$\dot{m}_{1234yf} =\frac{\dot{Q}_e}{q_e}=\frac{6.5\text{ kJ/s}}{96.67\text{ kJ/kg}}\approx0.06724\text{ kg/s}$$

### Compressor Power

$$\dot{W}_c=\dot{m}\,(h_2-h_1)=(0.06724\text{ kg/s})(395.931-366.52)\text{kJ/kg}\approx1.978\text{ kW}$$

### Cooling COP

$$\mathrm{COP}_R = \frac{\dot{Q}_e}{\dot{W}_c}=\frac{6.5\text{ kW}}{1.978\text{ kW}}\approx3.287$$

### Condenser Heat Rejection

$$\dot{Q}_c=\dot{Q}_e+\dot{W}_c=6.5+1.978=8.478\text{ kW}$$

### Compressor Inlet Volumetric Flow Rate

$$\dot{V}_1=\dot{m}\,v_1=(0.06724\text{ kg/s})(0.0482\text{ m}^3/\text{kg})\approx0.00324\text{ m}^3/\text{s}= 11.667\text{ m}^3/\text{h}$$

### Compressor pressure ratio

$$r_p=\frac{P_2}{P_1}=\frac{13.02\text{ bar}}{3.73\text{ bar}}\approx3.491$$

## Discussion on required changes to the system

The main difference when considering the required changes to the system between R-134a and R-1234yf stem from the change in refridgeration effect ($$q_e$$). $$q_{e,134}=129.20\text{ kJ/kg} > q_{e,yf}=96.67\text{kJ/kg}$$ This has a number of consequences in the system. Firstly, the compressor must handle significantly more volume to preserve the same cooling capacity. Since

$$\frac{V_{d,yf}}{V_{d,134}} = \frac{\dot{V}_{yf}}{\dot{V}_{134}}$$

and volumetric flow increased by

$$\frac{\dot{V}_{yf}}{\dot{V}_{134}} = \frac{11.667}{10.19} = 1.145\text{ or 14.5\% more flow}$$

This would require a larger compressor and expansion valve. For the compressor, another effect of the lower refridgeration effect is that the compressor must draw more power.

$$\dot{W}_{c,134}=1.79\text{ kW}<\dot{W}_{c,yf}=1.978\text{ kW}$$

or a 10.5% increase. This has effects on the COP and means that a new compressor or signficant changes are likely required. The expansion valve is also likely to need an overhaul as it must handle almost 33.6% more mass flow through it. On top of that, the quailty of the saturated mixture through it is changed. $$x_{exp,134}=0.329\neq x_{exp,yf} = \frac{h_4-h_f}{h_g-h_f}=0.396$$ The only change that is potentially beneficial is that the pressure required in the condenser is slightly decreased from 13.189 to 13.02 bar. Otherwise, the conversion to R-1234yf will likely require a change in the expansion valve and the compressor, but potentially other parts of the system like the lines.