---
layout: project
title: Changing Refrigerants ENGRD 2210
description: Understanding how changing the refrigerant will affect a cooling system.
technologies:
  - Thermodynamic cycle analysis
  - Refrigerant property tables
  - Interpolation
featured: false   # change to true to always show this project on your home page
image: /assets/images/cooling-system.webp
imagealt: Diagram of a car air-conditioning refrigeration cycle
---
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

For this class project, I analyzed what happens when an automobile air-conditioning system is converted from R-134a to R-1234yf. The question was simple: if the system has to provide the same cooling, what else changes?

## The system

The system is a vapor-compression refrigeration cycle with four states:

| Process | Component | What happens |
|---|---|---|
| 1 → 2 | Compressor | Work is added and pressure rises |
| 2 → 3 | Condenser | Heat is rejected |
| 3 → 4 | Expansion valve | Pressure drops at constant enthalpy |
| 4 → 1 | Evaporator | Heat is absorbed |

Both refrigerants were compared under the same conditions: 6.50 kW of cooling, a 5 °C evaporator, a 50 °C condenser, 75% compressor isentropic efficiency, and no superheat or subcooling. I also assumed steady operation with no pressure losses.

## R-134a baseline

| Quantity | R-134a value |
|---|---|
| Evaporator pressure (bar) | 3.626 |
| Condenser pressure (bar) | 13.189 |
| Refrigeration effect (kJ/kg) | 129.20 |
| Refrigerant mass flow rate (kg/s) | 0.05031 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 |
| Compressor power (kW) | 1.79 |
| Cooling COP | 3.63 |
| Condenser heat rejection (kW) | 8.29 |
| Compressor inlet volume flow (m³/h) | 10.19 |
| Compressor pressure ratio | 3.64 |

## My approach

I used the R-1234yf property tables to find the pressure, enthalpy, entropy and specific volume needed at each state. From these, I calculated mass flow rate, compressor power, coefficient of performance (COP), condenser heat rejection and compressor inlet volume flow. The R-134a values came from the baseline given in the assignment.

One detail stood out: an ideal compressor outlet (state 2s) falls inside the saturation dome, while the actual outlet (state 2) is superheated.

## Part A: Operating pressures

$$
\begin{aligned}
P_1 = P_4 &= P_{sat}(5\,^\circ\text{C}) = 3.731 \text{ bar} \\
P_2 = P_3 &= P_{sat}(50\,^\circ\text{C}) = 13.023 \text{ bar} \\
r_p &= \frac{P_2}{P_1} = \frac{13.023}{3.731} = 3.49 \quad (\text{R-134a: } 3.64)
\end{aligned}
$$

The R-1234yf pressure ratio is lower than the R-134a pressure ratio.

## Part B: Thermodynamic states

**State 1** (saturated vapor at 5 °C)

$$
\begin{aligned}
h_1 &= 366.52 \text{ kJ/kg} \\
s_1 &= 1.5987 \text{ kJ/(kg·K)} \\
v_1 &= 0.048235 \text{ m}^3\text{/kg}
\end{aligned}
$$

**State 3** (saturated liquid at 50 °C)

$$
\begin{aligned}
h_3 &= 269.85 \text{ kJ/kg}
\end{aligned}
$$

**State 4** (h4 = h3, at 5 °C)

$$
\begin{aligned}
x_4 &= \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.3959
\end{aligned}
$$

**State 2s** (s2s = s1, at 13.023 bar)

$$
\begin{aligned}
s_f &= 1.2312 < s_{2s} = 1.5987 < s_g = 1.6092 \;\Rightarrow\; \text{inside the saturation dome} \\
x_{2s} &= \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.97222 \\
h_{2s} &= h_f + x_{2s}(h_g - h_f) = 269.85 + (0.97222)(391.98 - 269.85) = 388.59 \text{ kJ/kg}
\end{aligned}
$$

**State 2**

$$
\begin{aligned}
\eta_c &= \frac{h_{2s} - h_1}{h_2 - h_1} \\
h_2 &= h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 395.95 \text{ kJ/kg}
\end{aligned}
$$

## R-1234yf state table

| State | P (bar abs) | T (°C) / phase | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) |
|---|---|---|---|---|---|
| 1 | 3.731 | 5, saturated vapor | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | 50, wet mixture (x = 0.972) | 388.59 | 1.5987 | – |
| 2 | 13.023 | 53.2, superheated vapor | 395.95 | – | – |
| 3 | 13.023 | 50, saturated liquid | 269.85 | 1.2312 | – |
| 4 | 3.731 | 5, wet mixture (x = 0.396) | 269.85 | – | – |

## Part C: System performance

$$
\begin{aligned}
q_e &= h_1 - h_4 = 366.52 - 269.85 = 96.67 \text{ kJ/kg} \\
\dot{m} &= \frac{\dot{Q}_e}{q_e} = \frac{6.50}{96.67} = 0.06724 \text{ kg/s} \\
\dot{W}_c &= \dot{m}(h_2 - h_1) = (0.06724)(395.95 - 366.52) = 1.979 \text{ kW} \\
\text{COP}_R &= \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50}{1.979} = 3.29 \\
\dot{Q}_c &= \dot{Q}_e + \dot{W}_c = 6.50 + 1.979 = 8.48 \text{ kW} \\
\dot{V}_1 &= \dot{m}v_1 = (0.06724)(0.048235) = 0.003243 \text{ m}^3\text{/s} = 11.68 \text{ m}^3\text{/h}
\end{aligned}
$$

## Part D: Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.95 | N/A |
| Mass flow rate (kg/s) | 0.0503 | 0.0672 | +33.6% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.29 | −9.6% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Pressure ratio | 3.64 | 3.49 | −4.0% |

## What it means

R-1234yf absorbs less heat per kilogram, so more of it has to circulate to provide the same cooling. At the same speed and volumetric efficiency, the compressor would need about 14.6% more displacement. The expansion valve would also need to be checked, since it has to pass more refrigerant.

The takeaway is that matching the cooling capacity does not mean the original hardware will still be the right fit.

## Limitations

This is a simplified comparison. A real system has pressure losses, superheat, subcooling, variable compressor speed and heat exchangers that affect the operating temperatures.