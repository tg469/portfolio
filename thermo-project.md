---
layout: project
title: Automobile Air Conditioning
description: Redesigning an automobile air-conditioning system using R-1234yf while maintaining the cooling capacity of the original R-134a system.
technologies:
  - Thermodynamics
  - Refrigeration Cycles
  - Microsoft Excel
  - Engineering Analysis
featured: true
image: /assets/images/cycle.png
imagealt: Automobile air-conditioning refrigeration cycle
---

## Project Overview

For my MAE 2210 Thermodynamics portfolio project, I analyzed the conversion of an automobile air-conditioning system from R-134a to R-1234yf while maintaining the same cooling capacity and operating temperatures.

The objective was to determine how changing the refrigerant affects system performance, energy consumption, and component design.

## Design Requirements

| Parameter | Specified Value |
|---|---:|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve | Isenthalpic |

## System Description

The system operates using a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator.

![Refrigeration cycle]({{ site.baseurl }}/assets/images/cycle.png)

### Assumptions

- Steady-state operation
- Negligible pressure losses
- Saturated vapor enters the compressor
- Saturated liquid leaves the condenser
- Isenthalpic expansion through the valve
- Negligible changes in kinetic and potential energy


## 1. R-1234yf Pressure Calculations

Using the R-1234yf saturated-temperature property table, I determined the evaporator and condenser pressures at 5°C and 50°C, respectively.

The evaporator pressure is 3.73 bar absolute, and the condenser pressure is 13.02 bar absolute. The resulting compressor pressure ratio is 3.491.

## 2. R-1234yf Thermodynamic State Analysis

The thermodynamic properties were determined using the supplied R-1234yf property tables. The isentropic compressor outlet enthalpy was calculated by interpolating between saturated liquid and saturated vapor properties.

![Pressure and state calculations](/assets/images/thermo-states.png)

### R-1234yf State Properties

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) |
|---|---|---:|---:|---:|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.52 |
| 2s | Isentropic compressor outlet | 13.02 | 50 | 388.59 |
| 2 | Actual compressor outlet | 13.02 | — | 395.94 |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 |
| 4 | Expansion-valve outlet | 3.73 | 5 | 269.85 |

At state 1, the additional properties needed for the compressor calculation are:

- Entropy: s₁ = 1.5987 kJ/(kg·K)
- Specific volume: v₁ = 0.0482 m³/kg

At state 4, the refrigerant is a two-phase mixture with a quality of x₄ = 0.3959.

The isentropic compressor outlet is a saturated mixture, while the actual compressor outlet is superheated vapor.

## 3. R-1234yf Performance Calculations

Using the calculated thermodynamic state properties and steady-state energy balances, I determined the refrigeration effect, required refrigerant mass flow rate, compressor power, cooling COP, condenser heat rejection, and compressor inlet volumetric flow rate.

![System performance calculations](/assets/images/thermo-performance.png)

## 4. R-134a and R-1234yf Performance Comparison

![Refrigerant comparison calculations](/assets/images/thermo-comparison.png)

| Quantity | R-134a Result | R-1234yf Result | Percent Change |
|---|---:|---:|---:|
| Evaporator pressure (bar absolute) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar absolute) | 13.189 | 13.02 | -1.28% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.6675 | +14.50% |
| Compressor pressure ratio | 3.64 | 3.491 | -4.10% |

The percentage change in absolute discharge enthalpy is omitted because the refrigerant property tables may use different reference states.

## 5. Engineering Discussion

The conversion from R-134a to R-1234yf results in a lower refrigeration effect, requiring a 33.65% increase in refrigerant mass flow rate to maintain the same cooling capacity.

The compressor inlet volumetric flow rate increases by 14.50%. Assuming constant compressor speed and volumetric efficiency, the compressor displacement must also increase by 14.50%.

The expansion valve may need to be resized or adjusted to accommodate the increased mass flow rate and different operating pressures.

Additionally, compressor power increases by approximately 10.53%, while the cooling COP decreases by 9.49%. The condenser must also accommodate a 2.27% increase in heat rejection.

These results demonstrate that changing the refrigerant may require modifications to multiple system components, even when the cooling capacity and operating temperatures remain unchanged.
