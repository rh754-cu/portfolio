---
layout: project
title: Truss Optimization and Design
description: Statics and Mechanics of Materials Class Project
sort_date: 2026-12-09
project_date: "December 2026"
technologies:
  - Excel

featured: false
image: /assets/images/pedestrian-truss-bridge/thumbnail-scan.jpg
imagealt: Truss Design
show_hero: false
---

## Goal

Design a lightweight pedestrian bridge across a gorge to support pedestrians safely while minimizing the total weight of the structure.

## Design Parameters

<table style="table-layout: fixed;">
<colgroup><col style="width: 60%;"><col style="width: 40%;"></colgroup>
<thead>
<tr><th>Parameter</th><th>Design specification</th></tr>
</thead>
<tbody>
<tr><td>Bridge span</td><td>12 m</td></tr>
<tr><td>Truss height</td><td>2.0–3.0 m</td></tr>
<tr><td>Bridge width</td><td>2.0 m</td></tr>
<tr><td>Total vertical pedestrian load</td><td>30 kN</td></tr>
<tr><td>Minimum factor of safety</td><td>2.0</td></tr>
<tr><td>Maximum vertical deflection</td><td>25 mm</td></tr>
<tr><td>Support conditions</td><td>Pin and roller</td></tr>
<tr><td>Structural configuration</td><td>Planar, pin-jointed truss</td></tr>
</tbody>
</table>

## Assumptions

- The pedestrian load is uniformly distributed.
- Loading is transferred symmetrically to the two longitudinal trusses.
- Truss-member self-weight is included in the final design verification.
- The structure is rigid and constructed from straight members connected by idealized pin joints.
- The bridge is symmetrical about its centerline.

## Member Forces

The 30-kN pedestrian load is divided equally between the two longitudinal trusses. For one truss, W = 15 kN, P<sub>A</sub> = 1.25 kN at each end, and P<sub>B</sub> = P<sub>C</sub> = P<sub>D</sub> = 2.50 kN, excluding member weight.


### Joint A

By symmetry, the support reaction is W/2 = 7.50 kN. Vertical equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mfrac><mrow><mi>W</mi></mrow><mrow><mn>2</mn></mrow></mfrac><mo>−</mo><msub><mi>P</mi><mi>A</mi></msub><mo>=</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>AE</mtext></msub><mo>=</mo><mfrac><mrow><mn>7.50</mn><mo>−</mo><mn>1.25</mn></mrow><mrow><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac><mo>=</mo><mn>8.84</mn><mtext> kN</mtext></math>

Horizontal equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>AB</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><mn>8.8388</mn><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><mn>6.25</mn><mtext> kN</mtext></math>

### Joint B

Vertical and horizontal equilibrium give:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>BE</mtext></msub><mo>=</mo><msub><mi>P</mi><mi>B</mi></msub><mo>=</mo><mn>2.50</mn><mtext> kN</mtext></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>BC</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>AB</mtext></msub><mo>=</mo><mn>6.25</mn><mtext> kN</mtext></math>

### Joint E

Vertical equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>AE</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><msub><mi>F</mi><mtext>BE</mtext></msub><mo>+</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>EC</mtext></msub><mo>=</mo><mfrac><mrow><msub><mi>F</mi><mtext>AE</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>−</mo><msub><mi>F</mi><mtext>BE</mtext></msub></mrow><mrow><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac><mo>=</mo><mfrac><mrow><mn>6.25</mn><mo>−</mo><mn>2.50</mn></mrow><mrow><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac><mo>=</mo><mn>5.30</mn><mtext> kN</mtext></math>

Horizontal equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>EF</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>+</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><mn>6.25</mn><mo>+</mo><mn>3.75</mn><mo>=</mo><mn>10.00</mn><mtext> kN</mtext></math>

### Joint C

Vertical equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>EC</mtext></msub><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><msub><mi>P</mi><mi>C</mi></msub><mo>+</mo><msub><mi>F</mi><mtext>FC</mtext></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FC</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>−</mo><msub><mi>P</mi><mi>C</mi></msub><mo>=</mo><mn>3.75</mn><mo>−</mo><mn>2.50</mn><mo>=</mo><mn>1.25</mn><mtext> kN</mtext></math>

Horizontal equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>CD</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>BC</mtext></msub><mo>+</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><mn>6.25</mn><mo>+</mo><mn>3.75</mn><mo>=</mo><mn>10.00</mn><mtext> kN</mtext></math>

### Joint F

Vertical equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FC</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>FD</mtext></msub><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FD</mtext></msub><mo>=</mo><mfrac><mrow><msub><mi>F</mi><mtext>FC</mtext></msub></mrow><mrow><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac><mo>=</mo><mfrac><mrow><mn>1.25</mn></mrow><mrow><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac><mo>=</mo><mn>1.77</mn><mtext> kN</mtext></math>

Horizontal equilibrium gives:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FF</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>EF</mtext></msub><mo>+</mo><msub><mi>F</mi><mtext>FD</mtext></msub><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><mo>=</mo><mn>10.00</mn><mo>+</mo><mn>1.25</mn><mo>=</mo><mn>11.25</mn><mtext> kN</mtext></math>

## Member-Force Summary

The forces below are for one truss under pedestrian loading, before applying the factor of safety. Each group occurs twice per truss, except FF, which occurs once. Values are calculated before rounding.

| Member | Length (m) | Force per member (kN) | Sense |
|---|---:|---:|---|
| FF | 4.000 | 11.25 | Compression |
| EF | 2.000 | 10.00 | Compression |
| CD | 2.000 | 10.00 | Tension |
| AE | 2.828 | 8.84 | Compression |
| AB | 2.000 | 6.25 | Tension |
| BC | 2.000 | 6.25 | Tension |
| EC | 2.828 | 5.30 | Tension |
| BE | 2.000 | 2.50 | Tension |
| FD | 2.828 | 1.77 | Tension |
| FC | 2.000 | 1.25 | Compression |
