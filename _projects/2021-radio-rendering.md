---
layout: project
title: Changing Refrigerants ENGRD 2210
description: Understanding how changing the refrigerant will affect a cooling system.
technologies:
  - Thermodynamic cycle analysis
  - Refrigerant property tables
  - Interpolation
featured: false   # change to true to always show this project on your home page
---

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

## My approach

I used the R-1234yf property tables to find the pressure, enthalpy, entropy and specific volume needed at each state. From these, I calculated mass flow rate, compressor power, coefficient of performance (COP), condenser heat rejection and compressor inlet volume flow. The R-134a values came from the baseline given in the assignment.

One detail stood out: an ideal compressor outlet (state 2s) falls inside the saturation dome, while the actual outlet (state 2) is superheated.

## Results

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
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