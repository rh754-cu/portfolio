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
- The pin-jointed layout is geometrically stable. Each straight member deforms axially.
- The bridge is symmetrical about its centerline.

## Member Force Derivations

For the preliminary truss selection (Pratt design):
<img src="{{ "/assets/images/pedestrian-truss-bridge/member-force-truss.png" | relative_url }}" loading="lazy">

P<sub>A</sub>, P<sub>B</sub>, P<sub>C</sub>, and P<sub>D</sub> denote the downward joint loads on one truss. W is its total applied load, giving A<sub>y</sub> = W/2 by symmetry. Member-forces are in the directions shown in the FBDs.

### Joint A

<div class="joint-analysis">
<figure class="project-figure joint-fbd">
  <img src="{{ "/assets/images/pedestrian-truss-bridge/joint-a-fbd.png" | relative_url }}" loading="lazy">
</figure>
<div class="joint-equations">
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>y</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mfrac><mrow><mi>W</mi></mrow><mrow><mn>2</mn></mrow></mfrac><mo>−</mo><msub><mi>P</mi><mi>A</mi></msub><mo>=</mo><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>AE</mtext></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>AE</mtext></msub><mo>=</mo><mfrac><mrow><mfrac><mrow><mi>W</mi></mrow><mrow><mn>2</mn></mrow></mfrac><mo>−</mo><msub><mi>P</mi><mi>A</mi></msub></mrow><mrow><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>x</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>AB</mtext></msub><mo>=</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>AE</mtext></msub></math>
</div>
</div>

### Joint B

<div class="joint-analysis">
<figure class="project-figure joint-fbd">
  <img src="{{ "/assets/images/pedestrian-truss-bridge/joint-b-fbd.png" | relative_url }}" loading="lazy">
</figure>
<div class="joint-equations">
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>y</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>BE</mtext></msub><mo>=</mo><msub><mi>P</mi><mi>B</mi></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>x</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>BC</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>AB</mtext></msub></math>
</div>
</div>

### Joint E

<div class="joint-analysis">
<figure class="project-figure joint-fbd">
  <img src="{{ "/assets/images/pedestrian-truss-bridge/joint-e-fbd.png" | relative_url }}" loading="lazy">
</figure>
<div class="joint-equations">
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>y</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>EB</mtext></msub><mo>+</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>EC</mtext></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>EC</mtext></msub><mo>=</mo><mfrac><mrow><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mo>−</mo><msub><mi>F</mi><mtext>EB</mtext></msub></mrow><mrow><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>x</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>EF</mtext></msub><mo>=</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>AE</mtext></msub><mo>+</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>EC</mtext></msub></math>
</div>
</div>

### Joint C

<div class="joint-analysis">
<figure class="project-figure joint-fbd">
  <img src="{{ "/assets/images/pedestrian-truss-bridge/joint-c-fbd.png" | relative_url }}" loading="lazy">
</figure>
<div class="joint-equations">
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>y</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mo>=</mo><msub><mi>P</mi><mi>C</mi></msub><mo>+</mo><msub><mi>F</mi><mtext>CF</mtext></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>CF</mtext></msub><mo>=</mo><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>EC</mtext></msub><mo>−</mo><msub><mi>P</mi><mi>C</mi></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>x</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>CD</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>BC</mtext></msub><mo>+</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>EC</mtext></msub></math>
</div>
</div>

### Joint F

<div class="joint-analysis">
<figure class="project-figure joint-fbd">
  <img src="{{ "/assets/images/pedestrian-truss-bridge/joint-f-fbd.png" | relative_url }}" loading="lazy">
</figure>
<div class="joint-equations">
<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>y</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>CF</mtext></msub><mo>=</mo><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>FD</mtext></msub></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FD</mtext></msub><mo>=</mo><mfrac><mrow><msub><mi>F</mi><mtext>CF</mtext></msub></mrow><mrow><mi>sin</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo></mrow></mfrac></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mo>∑</mo><msub><mi>F</mi><mi>x</mi></msub><mo>=</mo><mn>0</mn></math>

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>F</mi><mtext>FF</mtext></msub><mo>=</mo><msub><mi>F</mi><mtext>EF</mtext></msub><mo>+</mo><mi>cos</mi><mo>(</mo><mn>45</mn><mo>°</mo><mo>)</mo><msub><mi>F</mi><mtext>FD</mtext></msub></math>
</div>
</div>

## Material Requirements

I checked each member against yield and each compression member against Euler buckling. N is the magnitude of the axial force in one member.

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>σ</mi><mo>=</mo><mfrac><mi>N</mi><mi>A</mi></mfrac><mspace width="3em"/><msub><mi>N</mi><mtext>cr</mtext></msub><mo>=</mo><mfrac><mrow><msup><mi>π</mi><mn>2</mn></msup><mi>E</mi><mi>I</mi></mrow><msup><mi>L</mi><mn>2</mn></msup></mfrac></math>

With a factor of safety of 2:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>A</mi><msub><mi>σ</mi><mi>y</mi></msub><mo>≥</mo><mn>2</mn><mi>N</mi><mspace width="3em"/><mi>I</mi><mi>E</mi><mo>≥</mo><mfrac><mrow><mn>2</mn><mi>N</mi><msup><mi>L</mi><mn>2</mn></msup></mrow><msup><mi>π</mi><mn>2</mn></msup></mfrac></math>

<div class="project-bom-scroll" style="white-space: nowrap;" markdown="1">

| Member | Beam force (kN) | Sense | Length (m) | A·σ<sub>y</sub> min (mm²·MPa) | I<sub>min</sub>·E min (mm⁴·GPa) |
|---|---:|---|---:|---:|---:|
| FF | 11.25 | Comp | 4.00 | 22,500 | 3.648E+07 |
| EF | 10.00 | Comp | 2.00 | 20,000 | 8.106E+06 |
| CD | 10.00 | Tens | 2.00 | 20,000 | - |
| AE | 8.84 | Comp | 2.83 | 17,678 | 1.432E+07 |
| EC | 5.30 | Tens | 2.83 | 10,607 | - |
| AB | 6.25 | Tens | 2.00 | 12,500 | - |
| BC | 6.25 | Tens | 2.00 | 12,500 | - |
| FD | 1.77 | Tens | 2.83 | 3,536 | - |
| CF | 1.25 | Comp | 2.00 | 2,500 | 1.013E+06 |
| BE | 2.50 | Tens | 2.00 | 5,000 | - |

</div>

For the first iteration, the member forces above are due to pedestrian loading alone. For each member, a material and section selection could be completed, with A, σ<sub>y</sub>, E, I, satisfying these minimum values. Then, a maximum deflection could be determined, to ensure no deflection greater than 25 mm.

Also, the weights of each member would need to be determined, and the loading conditions updated. However, this would result in new member forces, and thus, new material and section requirements.

## Optimization with Excel

### Iteration 1

I decided to create an Excel spreadsheet to expedite this process and help me find a more optimal design. I used my derived sequence of equations for quickly finding member loads. These were verified by my hand calculations from earlier. Additionally, the yield stress and Euler buckling equations could be easily output.

<img src="{{ "/assets/images/pedestrian-truss-bridge/initial-excel-spreadsheet.png" | relative_url }}" style="background: #fff;" loading="lazy">

I imported from my textbook property tables for common materials and section shapes to additional tabs, and generated a list of rectangular sections from 5 × 5 mm to 100 × 100 mm, in 1 mm increments, with their areas and second moments of area for the sections table.

This was to facilitate my next step. I prompted Claude Opus 5.5 to write a simple Excel macro which would solve, for each member, and every combination of listed material and section, the Aσ<sub>y</sub> and EI minimum inequalities (1,449,600 candidates). From valid candidates, the lightest candidate would be chosen per member. It takes about 5 seconds to run. I validated the script's effectiveness by reading it and by checking the inequalities for the results it returned.

I had to make changes, including removing unsuitable materials such as magnesium AZ31 and AZ80 from the candidate list. The macro also chose unrealistically narrow dimensions for members under small, tensioned loads. I used L/r ≤ 300 as a screening criterion, with r calculated about the weakest principal axis. I used that same axis and the full pin-to-pin length for the Euler check.

Given the material selections, I made another output table for the unit load deflection method (virtual work method) to determine the deflection at D. I checked the other joints to verify that D has the largest downward displacement for this loading.

The deflection is the sum

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>δ</mi><mtext>max</mtext></msub><mo>=</mo><munder><mo>∑</mo><mi>b</mi></munder><mfrac><mrow><msub><mi>N</mi><mi>b</mi></msub><msub><mi>n</mi><mi>b</mi></msub><msub><mi>L</mi><mi>b</mi></msub></mrow><mrow><msub><mi>E</mi><mi>b</mi></msub><msub><mi>A</mi><mi>b</mi></msub></mrow></mfrac></math>

over the 19 members of one truss. N<sub>b</sub> is the signed service force and n<sub>b</sub> is the signed member force per unit downward load at D on that truss. At joint D, 2n<sub>FD</sub> sin(45°) = 1. FF occurs once in the sum and every other row represents two mirrored members.

<img src="{{ "/assets/images/pedestrian-truss-bridge/member-selection-unit-load.png" | relative_url }}" style="background: #fff;" loading="lazy">

For the next iteration I added member self-weight to the pedestrian loads at the lower panel points. I assigned one quarter of FF’s weight to each C and one half to D. Across both trusses, the seven joint loads sum to 31.3011 kN, including 1.3011 kN of member weight.

### Iteration 2

Including self-weight changed two selections. EF went from a 2014-T6 L64 × 64 × 6.4 to a 5456-H116 L76 × 76 × 6.4. AE kept its L76 × 76 × 6.4 section and changed from 5456-H116 to 2014-T6.

<img src="{{ "/assets/images/pedestrian-truss-bridge/iteration-2-spreadsheet.png" | relative_url }}" style="background: #fff;" loading="lazy">

### Convergence

I used the updated member weights in iteration 3. The load on both trusses totaled 31.3416 kN. All ten material and section selections stayed the same.

<img src="{{ "/assets/images/pedestrian-truss-bridge/convergence-spreadsheet.png" | relative_url }}" style="background: #fff;" loading="lazy">

The two trusses have a combined mass of **136.76 kg** and a weight of **1.3416 kN**.

Under the combined pedestrian and member loads, D deflects **6.20 mm downward**, within the 25 mm limit. AE dominates buckling with a factor of safety of **2.046**. CD dominates axial yield with a factor of safety of **6.85**.

<img src="{{ "/assets/images/pedestrian-truss-bridge/thumbnail-scan.jpg" | relative_url }}" loading="lazy">

The lack of a center vertical member was chosen because it would bear no loads. It would, however, limit the tendency of FF to buckle, allowing a lighter FF member, and perhaps a lighter truss overall. I did not size the vertical member as a brace because determining its required material properties would require a separate buckling analysis. The weight, material properties, or attachment of the pedestrian walkway itself were not considered either, neither were the requirements for the pins which hold the members together.