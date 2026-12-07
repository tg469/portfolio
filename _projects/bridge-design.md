---
layout: project
title: Bridge Design
description: Designing a cost effective bridge using the given requirements and factor of safety.
technologies:
  - Statics and Mechanics of Solids
featured: true
image: /assets/images/bridge/bridge-thumbnail.png
imagealt: bridge
---

## Project Overview

The objective of this project is to design a lightweight pedestrian bridge while satisfying the required strength and deflection constraints.

| Design Parameter | Requirement |
|---|---|
| Span | 12 m |
| Width | 2 m |
| Height | 2–3 m |
| Pedestrian Load | 30 kN |
| Minimum Factor of Safety | 2 |
| Maximum Deflection | 25 mm |

## Initial Design

I chose a variable-height Warren truss with four panels. Since the bending moment is greatest at the center of the bridge, increasing the height toward the center reduces the chord forces.

## Truss Geometry

The bridge consists of two identical longitudinal trusses. Each truss has 15 members, 9 joints, and four 3-meter panels. The outer upper joints have a height of 2 m, while the inner upper joints have a height of 3 m.

![Truss Geometry]({{ site.baseurl }}/assets/images/bridge/03-selected-geometry.png)

## Loading and Free Body Diagram

The 30 kN pedestrian load is distributed equally between the two trusses. Each truss supports a uniformly distributed load of 1.25 kN/m. The load is transferred to the bottom joints.

![Loading]({{ site.baseurl }}/assets/images/bridge/04-loading-and-member-lengths.png)

## Member Force Analysis

The method of joints was used to determine the internal member forces. Symmetry was used to simplify the calculations.

![Member Forces]({{ site.baseurl }}/assets/images/bridge/05-member-force-analysis.png)

## Material Selection

Titanium was selected because of its high strength-to-weight ratio.

| Material Property | Value |
|---|---|
| Density | 4730 kg/m³ |
| Yield Strength | 830 MPa |
| Young's Modulus | 115 GPa |
| Allowable Normal Stress | 415 MPa |

![Material Selection]({{ site.baseurl }}/assets/images/bridge/06-material-and-strength.png)

## Vertical Deflection Analysis

The unit-load method was used to determine the vertical deflection at the center of the bridge. A virtual downward unit load was applied at joint C, and the resulting member forces were calculated.

![Unit Load Analysis]({{ site.baseurl }}/assets/images/bridge/07-unit-load-analysis.png)

The individual member contributions were calculated while leaving the cross-sectional areas unknown.

![Deflection Calculations]({{ site.baseurl }}/assets/images/bridge/08-deflection-equations.png)

## Cross-Section Selection

Solid circular cross sections were selected for all members. To simplify construction and analysis, all members were assigned the same diameter.

The minimum cross-sectional area was determined using the factor of safety and deflection constraints. Deflection was found to be the controlling constraint.

![Area Calculations]({{ site.baseurl }}/assets/images/bridge/09-minimum-area-checks.png)

## Self-Weight Calculations

## Self-Weight Calculations

The total length of all members in one truss is 44.741 m.

The total self-weight is calculated using:

W = ρALg

W = (4730)(A × 10⁻⁶)(44.741)(9.81)

W = 2.076A N

The percentage increase in loading due to self-weight is:

Percentage increase = (2.076A / 15000) × 100

Percentage increase = 0.01384A %

Self-weight's effect is approximated by proportionally increasing the original loading and deflection.

### Updated Deflection Constraint

δ = (1102.4746/A)(1 + 0.0001384A)

δ = 1102.4746/A + 0.15258

Setting the maximum deflection equal to 25 mm:

25 = 1102.4746/A + 0.15258

A = 44.370 mm²

### Final Diameter Selection

d = √(4A/π)

d = 7.516 mm

|---|---:|
| Selected diameter | 7.52 mm |
| Actual cross-sectional area | 44.415 mm² |
| Estimated final deflection | 24.974 mm |
| Total mass of both trusses | 18.80 kg |

![Final Calculations]({{ site.baseurl }}/assets/images/bridge/10-area-selection-and-mass.png)

## Final Design
## Final Truss Design

The final design consists of two identical variable-height Warren trusses constructed from solid circular titanium members with a diameter of 7.52 mm.

![Final Truss Design]({{ site.baseurl }}/assets/images/bridge/11-final-truss-drawing.png)

## Conclusion

The variable-height Warren truss was designed to reduce material usage while maintaining sufficient strength and stiffness. The final diameter was selected based on the deflection constraint, factor of safety, and consideration of member self-weight.

Using identical circular cross sections simplifies manufacturing and assembly. 
