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
- Cooling COP: 3.63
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

The system is split into high- and low-pressure halves. Using the R-1234yf property tables, the evaporator pressure is
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>P</mi><mi>e</mi></msub><mo>=</mo><msub><mi>P</mi><mtext>sat</mtext></msub><mo>(</mo><mn>5</mn><mtext> °C</mtext><mo>)</mo><mo>=</mo><mn>3.73</mn><mtext> bar absolute</mtext></math>

and the condenser pressure is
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

At the outlet, the quality of the saturated mixture is given by
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mn>4</mn></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><msub><mi>h</mi><mi>g</mi></msub><mo>−</mo><msub><mi>h</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>269.85</mn><mo>=</mo><mn>206.51</mn><mo>+</mo><msub><mi>x</mi><mn>4</mn></msub><mo>(</mo><mn>366.52</mn><mo>−</mo><mn>206.51</mn><mo>)</mo><mo>,</mo><mspace width="1em"/><msub><mi>x</mi><mn>4</mn></msub><mo>=</mo><mn>0.396</mn></math>


At state 2s for an ideal, isentropic compressor, s₂ₛ = s₁ and the refrigerant is a saturated mixture:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>s</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><msub><mi>s</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><msub><mi>s</mi><mi>g</mi></msub><mo>−</mo><msub><mi>s</mi><mi>f</mi></msub><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mn>1.5987</mn><mo>=</mo><mn>1.2312</mn><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><mn>1.6092</mn><mo>−</mo><mn>1.2312</mn><mo>)</mo><mo>,</mo><mspace width="1em"/><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><mn>0.972</mn></math>

The isentropic outlet enthalpy is
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>h</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>=</mo><msub><mi>h</mi><mi>f</mi></msub><mo>+</mo><msub><mi>x</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>(</mo><msub><mi>h</mi><mi>g</mi></msub><mo>−</mo><msub><mi>h</mi><mi>f</mi></msub><mo>)</mo><mo>=</mo><mn>389</mn><mtext> kJ/kg</mtext></math>

At state 2, the compressor efficiency gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>η</mi><mi>c</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>h</mi><mrow><mn>2</mn><mi>s</mi></mrow></msub><mo>−</mo><msub><mi>h</mi><mn>1</mn></msub></mrow><mrow><msub><mi>h</mi><mn>2</mn></msub><mo>−</mo><msub><mi>h</mi><mn>1</mn></msub></mrow></mfrac><mo>=</mo><mn>0.75</mn><mspace width="1em"/><mo>→</mo><mspace width="1em"/><msub><mi>h</mi><mn>2</mn></msub><mo>=</mo><mn>396</mn><mtext> kJ/kg</mtext></math>
