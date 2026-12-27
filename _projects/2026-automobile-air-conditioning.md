---
published: false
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

### Assumptions for Both Refrigerants

- Steady-state operation
- Negligible pressure losses in the evaporator, condenser, and connecting lines
- Saturated vapor enters the compressor (zero suction superheat)
- Saturated liquid leaves the condenser (zero liquid subcooling)
- Expansion valve is isenthalpic: h<sub>4</sub> = h<sub>3</sub>
- Compressor isentropic efficiency is 75% for both refrigerants
- Changes in kinetic and potential energy are negligible

### R-134a Baseline Summary

<table style="table-layout: fixed;">
<colgroup><col style="width: 60%;"><col style="width: 40%;"></colgroup>
<tbody>
<tr><td>Evaporator pressure</td><td>3.626 bar absolute</td></tr>
<tr><td>Condenser pressure</td><td>13.189 bar absolute</td></tr>
<tr><td>Refrigeration effect</td><td>129.20 kJ/kg</td></tr>
<tr><td>Refrigerant mass flow rate</td><td>0.05031 kg/s</td></tr>
<tr><td>Compressor discharge enthalpy</td><td>286.22 kJ/kg</td></tr>
<tr><td>Compressor power</td><td>1.79 kW</td></tr>
<tr><td>Cooling coefficient of performance</td><td>3.63</td></tr>
<tr><td>Condenser heat rejection</td><td>8.29 kW</td></tr>
<tr><td>Compressor inlet volume flow</td><td>10.19 m³/h</td></tr>
<tr><td>Compressor pressure ratio</td><td>3.64</td></tr>
</tbody>
</table>

### Fixed Design Requirements

<table style="table-layout: fixed;">
<colgroup><col style="width: 60%;"><col style="width: 40%;"></colgroup>
<tbody>
<tr><td>Evaporator cooling capacity</td><td>6.50 kW</td></tr>
<tr><td>Evaporator saturation temperature</td><td>5 °C</td></tr>
<tr><td>Condenser saturation temperature</td><td>50 °C</td></tr>
<tr><td>Compressor inlet superheat</td><td>0 K</td></tr>
<tr><td>Condenser outlet subcooling</td><td>0 K</td></tr>
<tr><td>Compressor isentropic efficiency</td><td>0.75</td></tr>
<tr><td>Expansion valve</td><td>Isenthalpic</td></tr>
</tbody>
</table>

## Design

### R-1234yf Operating Pressures

The system is split into high- and low-pressure halves. Using the R-1234yf property tables, the evaporator pressure is:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>P</mi><mi>e</mi></msub><mo>=</mo><msub><mi>P</mi><mtext>sat</mtext></msub><mo>(</mo><mn>5</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>3.73</mn><mtext> bar absolute</mtext></math>

and the condenser pressure is:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>P</mi><mi>c</mi></msub><mo>=</mo><msub><mi>P</mi><mtext>sat</mtext></msub><mo>(</mo><mn>50</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>13.0</mn><mtext> bar absolute</mtext></math>

For a compressor pressure ratio of 3.49 versus 3.64 for R-134a, a 4.03% reduction.

### Thermodynamic States

At state 1, the R-1234yf tables properties for saturated vapor at 5 °C give:

| <span style="white-space: nowrap;">h<sub>1</sub> (kJ/kg)</span> | <span style="white-space: nowrap;">s<sub>1</sub> (kJ/(kg·K))</span> | <span style="white-space: nowrap;">v<sub>1</sub> (m³/kg)</span> |
|---:|---:|---:|
| 366.5200 | 1.5987 | 0.0482 |

At states 3 and 4, h<sub>3</sub> = h<sub>f</sub>:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mn>3</mn></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>(</mo><mn>50</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>270.</mn><mtext> kJ/kg</mtext></math>

Since the expansion valve is isenthalpic, h<sub>4</sub> = h<sub>3</sub>.

At the outlet, the quality of the saturated mixture is given by:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mn>4</mn></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><msub><mi>h</mi><mi>g</mi></msub><mo>−</mo><msub><mi>h</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>269.85</mn><mo>=</mo><mn>206.51</mn><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><mn>366.52</mn><mo>−</mo><mn>206.51</mn><mo>)</mo><mo>,</mo><mspace width="1em"/><msub><mi>x</mi><mn>4</mn></msub><mo>=</mo><mn>0.396</mn></math>

At state 2s for an ideal, isentropic compressor, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K). At 50 °C, s<sub>f</sub> = 1.2312 and s<sub>g</sub> = 1.6092, so the refrigerant is a saturated mixture:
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

| <span style="white-space: nowrap;">State</span> | <span style="white-space: nowrap;">P (bar abs.)</span> | <span style="white-space: nowrap;">T (°C)</span> | <span style="white-space: nowrap;">Phase</span> | <span style="white-space: nowrap;">h (kJ/kg)</span> | <span style="white-space: nowrap;">s (kJ/(kg·K))</span> | <span style="white-space: nowrap;">v (m³/kg)</span> |
|---|---:|---:|---|---:|---:|---:|
| 1 | 3.73 | 5 | Saturated vapor | 367 | 1.60 | 0.0482 |
| 2s | 13.0 | 50 | Saturated mixture<br>x<sub>2s</sub> = 0.972 | 389 | 1.60 | — |
| 2 | 13.0 | — | Superheated vapor | 396 | — | — |
| 3 | 13.0 | 50 | Saturated liquid | 270. | — | — |
| 4 | 3.73 | 5 | Saturated mixture<br>x<sub>4</sub> = 0.396 | 270. | — | — |

### R-1234yf System Performance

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

| <span style="white-space: nowrap;">Quantity</span> | <span style="white-space: nowrap;">R-134a</span> | <span style="white-space: nowrap;">R-1234yf</span> | <span style="white-space: nowrap;">Change</span> |
|---|---:|---:|---:|
| Refrigerant mass flow rate (kg/s) | 0.0503 | 0.0672 | +33.7% |
| Compressor inlet volumetric flow (m³/h) | 10.2 | 11.7 | +14.5% |
| Compressor displacement, relative to R-134a | — | ×1.145 | +14.5% |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP | 3.63 | 3.29 | −9.59% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.29% |
| Evaporator pressure (bar) | 3.63 | 3.73 | +2.87% |
| Condenser pressure (bar) | 13.2 | 13.0 | −1.28% |
| Evaporator cooling capacity (kW) | 6.50 | 6.50 | 0% |

Changing the refrigerant would likely require significant adjustments to the system components. Using R-1234yf at these conditions means, as shown, a greater mass flow rate is required to achieve the same cooling capacity. Thus, a larger displacement compressor is required, or one with greater rotational speed or volumetric efficiency. Furthermore, depending on the expansion valve, it may require tuning or replacement to accommodate the change in pressure difference and additional mass flow.
