---
layout: project
title: Air-Conditioning System Conversion to R-1234yf
description: Thermodynamics Class Project
sort_date: 2026-12-01
project_date: "December 2026"
technologies:
  - Thermodynamics

featured: false
image: /assets/images/automobile-ac/refrigeration-cycle.png
imagealt: refrigeration cycle schematic
show_hero: false
---

## Goal

An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature.

## System Description

![Vapor-compression refrigeration cycle showing the compressor, condenser, expansion valve, and evaporator]({{ "/assets/images/automobile-ac/refrigeration-cycle.png" | relative_url }})

### Assumptions for both refrigerants

- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor (zero suction superheat)
- Saturated liquid leaves the condenser (zero liquid subcooling)
- Expansion valve is isenthalpic: h₄ = h₃
- Compressor isentropic efficiency is 75% for both refrigerants
- Changes in kinetic and potential energy are negligible

### R-134a baseline summary

- Evaporator pressure: 3.626 bar absolute
- Condenser pressure: 13.189 bar absolute
- Refrigeration effect: 129.20 kJ/kg
- Refrigerant mass flow rate: 0.05031 kg/s
- Compressor discharge enthalpy: 286.22 kJ/kg
- Compressor power: 1.79 kW
- Cooling coefficient of performance: 3.63
- Condenser heat rejection: 8.29 kW
- Compressor inlet volume flow: 10.19 m³/h
- Compressor pressure ratio: 3.64

### Fixed design requirements

- Evaporator cooling capacity: 6.50 kW
- Evaporator saturation temperature: 5 °C
- Condenser saturation temperature: 50 °C
- Compressor inlet superheat: 0 K
- Condenser outlet subcooling: 0 K
- Compressor isentropic efficiency: 0.75
- Expansion valve: isenthalpic

## Design

### R-1234yf operating pressures

The system is split into high- and low-pressure halves. Using the R-1234yf property tables, the evaporator pressure is:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>P</mi><mi>e</mi></msub><mo>=</mo><msub><mi>P</mi><mtext>sat</mtext></msub><mo>(</mo><mn>5</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>3.73</mn><mtext> bar absolute</mtext></math>

and the condenser pressure is:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>P</mi><mi>c</mi></msub><mo>=</mo><msub><mi>P</mi><mtext>sat</mtext></msub><mo>(</mo><mn>50</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>13.0</mn><mtext> bar absolute</mtext></math>

For a compressor pressure ratio of 3.49 versus 3.64 for R-134a, a 4.03% reduction.

### Thermodynamic States

At state 1, the R-1234yf tables properties for saturated vapor at 5°C give:

- h₁ = 366.5200 kJ/kg
- s₁ = 1.5987 kJ/(kg·K)
- v₁ = 0.0482 m³/kg

At states 3 and 4, h₃ = h<sub>f</sub>:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mn>3</mn></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>(</mo><mn>50</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>270.</mn><mtext> kJ/kg</mtext></math>

Since the expansion valve is isenthalpic, h₄ = h₃.

At the outlet, the quality of the saturated mixture is given by:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mn>4</mn></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><msub><mi>h</mi><mi>g</mi></msub><mo>−</mo><msub><mi>h</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>269.85</mn><mo>=</mo><mn>206.51</mn><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><mn>366.52</mn><mo>−</mo><mn>206.51</mn><mo>)</mo><mo>,</mo><mspace width="1em"/><msub><mi>x</mi><mn>4</mn></msub><mo>=</mo><mn>0.396</mn></math>


At state 2s for an ideal, isentropic compressor, s₂ₛ = s₁ = 1.5987 kJ/(kg·K). At 50 °C, s<sub>f</sub> = 1.2312 and s<sub>g</sub> = 1.6092, so the refrigerant is a saturated mixture:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>s</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><msub><mi>s</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><msub><mi>s</mi><mi>g</mi></msub><mo>−</mo><msub><mi>s</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>1.5987</mn><mo>=</mo><mn>1.2312</mn><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><mn>1.6092</mn><mo>−</mo><mn>1.2312</mn><mo>)</mo><mo>,</mo><mspace width="1em"/><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><mn>0.972</mn></math>

whose enthalpy is:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><msub><mi>h</mi><mi>g</mi></msub><mo>−</mo><msub><mi>h</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><mn>269.85</mn><mo>+</mo><mn>0.9722</mn><mo>(</mo><mn>391.98</mn><mo>−</mo><mn>269.85</mn><mo>)</mo><mo>=</mo><mn>389</mn><mtext> kJ/kg</mtext></math>

At state 2, the compressor efficiency gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>η</mi><mi>c</mi></msub><mo>=</mo><mn>0.75</mn><mo>=</mo><mfrac><mrow><msub><mi>h</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>−</mo><msub><mi>h</mi><mn>1</mn></msub></mrow><mrow><msub><mi>h</mi><mn>2</mn></msub><mo>−</mo><msub><mi>h</mi><mn>1</mn></msub></mrow></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>0.75</mn><mo>=</mo><mfrac><mrow><mn>388.5875</mn><mo>−</mo><mn>366.52</mn></mrow><mrow><msub><mi>h</mi><mn>2</mn></msub><mo>−</mo><mn>366.52</mn></mrow></mfrac><mo>,</mo><mspace width="1em"/><msub><mi>h</mi><mn>2</mn></msub><mo>=</mo><mn>396</mn><mtext> kJ/kg</mtext></math>

### R-1234yf system performance

Refrigeration effect:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>q</mi><mi>e</mi></msub><mo>=</mo><msub><mi>h</mi><mn>1</mn></msub><mo>−</mo><msub><mi>h</mi><mn>4</mn></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>q</mi><mi>e</mi></msub><mo>=</mo><mn>366.52</mn><mo>−</mo><mn>269.85</mn><mo>=</mo><mn>96.7</mn><mtext> kJ/kg</mtext></math>

Refrigerant mass flow rate:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>Q</mi><mo>˙</mo></mover><mi>e</mi></msub><mo>=</mo><mover><mi>m</mi><mo>˙</mo></mover><msub><mi>q</mi><mi>e</mi></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mover><mi>m</mi><mo>˙</mo></mover><mo>=</mo><mfrac><mrow><mn>6.50</mn></mrow><mrow><mn>96.67</mn></mrow></mfrac><mo>=</mo><mn>0.0672</mn><mtext> kg/s</mtext></math>

Compressor power:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>W</mi><mo>˙</mo></mover><mi>c</mi></msub><mo>=</mo><mover><mi>m</mi><mo>˙</mo></mover><mo>(</mo><msub><mi>h</mi><mn>2</mn></msub><mo>−</mo><msub><mi>h</mi><mn>1</mn></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>W</mi><mo>˙</mo></mover><mi>c</mi></msub><mo>=</mo><mn>0.06724</mn><mo>(</mo><mn>395.9</mn><mo>−</mo><mn>366.5</mn><mo>)</mo><mo>=</mo><mn>1.98</mn><mtext> kW</mtext></math>

Cooling coefficient of performance:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi mathvariant="normal">COP</mi><mi>R</mi></msub><mo>=</mo><mfrac><mrow><msub><mover><mi>Q</mi><mo>˙</mo></mover><mi>e</mi></msub></mrow><mrow><msub><mover><mi>W</mi><mo>˙</mo></mover><mi>c</mi></msub></mrow></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi mathvariant="normal">COP</mi><mi>R</mi></msub><mo>=</mo><mfrac><mrow><mn>6.50</mn></mrow><mrow><mn>1.978</mn></mrow></mfrac><mo>=</mo><mn>3.29</mn></math>

Condenser heat rejection:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>Q</mi><mo>˙</mo></mover><mi>c</mi></msub><mo>=</mo><msub><mover><mi>Q</mi><mo>˙</mo></mover><mi>e</mi></msub><mo>+</mo><msub><mover><mi>W</mi><mo>˙</mo></mover><mi>c</mi></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>Q</mi><mo>˙</mo></mover><mi>c</mi></msub><mo>=</mo><mn>6.50</mn><mo>+</mo><mn>1.978</mn><mo>=</mo><mn>8.48</mn><mtext> kW</mtext></math>

Compressor inlet volumetric flow rate:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>V</mi><mo>˙</mo></mover><mn>1</mn></msub><mo>=</mo><mover><mi>m</mi><mo>˙</mo></mover><msub><mi>v</mi><mn>1</mn></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mover><mi>V</mi><mo>˙</mo></mover><mn>1</mn></msub><mo>=</mo><mn>0.06724</mn><mo>(</mo><mn>0.0482</mn><mo>)</mo><mo>=</mo><mn>0.00324</mn><mtext> m³/s</mtext><mo>=</mo><mn>11.7</mn><mtext> m³/h</mtext></math>

Required compressor displacement, assuming unchanged compressor speed and volumetric efficiency:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mfrac><msub><mi>V</mi><mtext>d,yf</mtext></msub><msub><mi>V</mi><mtext>d,134a</mtext></msub></mfrac><mo>=</mo><mfrac><msub><mover><mi>V</mi><mo>˙</mo></mover><mtext>1,yf</mtext></msub><msub><mover><mi>V</mi><mo>˙</mo></mover><mtext>1,134a</mtext></msub></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mfrac><msub><mi>V</mi><mtext>d,yf</mtext></msub><msub><mi>V</mi><mtext>d,134a</mtext></msub></mfrac><mo>=</mo><mfrac><mn>11.67</mn><mn>10.19</mn></mfrac><mo>=</mo><mn>1.15</mn></math>

## Evaluation

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Refrigerant mass flow rate (kg/s) | 0.0503 | 0.0672 | +33.7% |
| Compressor inlet volumetric flow (m³/h) | 10.2 | 11.7 | +14.5% |
| Compressor displacement, relative to R-134a | - | x1.145 | +14.5% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.29 | −9.59% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.29% |
| Evaporator pressure (bar) | 3.63 | 3.73 | +2.87% |
| Condenser pressure (bar) | 13.2 | 13.0 | −1.28% |
| Evaporator cooling capacity (kW) | 6.50 | 6.50 | 0% |

Changing the refrigerant would likely require significant adjustments to the system components. The worse cooling coefficient of performance of R-134yf at these conditions means, as shown, a greater mass flow rate is required to achieve the same cooling capacity. Thus, a larger displacement compressor is required, or one with greater rotational speed or efficiency. Furthermore, depending on the expansion valve, it may not be able to accomodate the change in pressure difference and the addition mass flow.
