---
layout: project
title: Endplate Optimization and Integration
description: Cornell Design Build Fly
sort_date: 2026-09-01
project_date: "Sept – Oct 2026"
technologies:
  - ANSYS Fluent
  - Flow5
  - SolidWorks
  - Laser Cutting
featured: true
image: /assets/images/Endplate%20optimization/Endplate_3.1.png
imagealt: ANSYS Fluent streamlines at the wingtip with the final endplate
show_hero: false
---

## Overview:

I am responsible for the analysis, optimization, design, and integration of wingtip devices for Cornell Design Build Fly’s 2027 competition aircraft. I first evaluated whether winglets or endplates would benefit the aircraft, then developed and optimized an endplate design that was manufactured and flight-tested on our first aircraft iteration, and CFD-evaluated to increase net wing lift by 11.4%.

## Concept:

On a wing, the pressure difference between the upper and lower surfaces causes air to flow around the wingtips from bottom to top, forming trailing vortices. The kinetic energy of these vortices is removed from the aircraft, so it is associated with induced drag. The overflow also weakens the pressure gradient near the wingtips, reducing the wing’s effective lift. Wingtip devices such as winglets and endplates can weaken these effects and improve aerodynamic efficiency, though their benefits must be assessed against added weight, drag, cost, and manufacturing complexity.

I initially considered both three-dimensional winglets and flat endplates. However, the wing design was already too far along to justify the changes needed to accommodate winglets within the competition’s six-foot span limit, so I focused on endplates.

Endplates could also be laser-cut from basswood, with holes for the wing spars, and attached to the outermost ribs. This made them very practical to manufacture and integrate into the existing wing design.

## Simulation & Optimizer:

The team initially used AeroSandbox for optimization. When I ran the winglet optimizer, it did not produce reasonable geometries without artificial constraints. From this and research, I determined AeroSandbox was not effective at capturing the wingtip vortex effects relevant to this project. Furthermore, it was ineffective in simulating the thin, vertical endplates which I shifted focus to.

I also experimented with Flow5 before selecting ANSYS Fluent for the optimization. I rebuilt the optimizer around Fluent and changed the search approach from differential evolution to gradient ascent. Over several optimization runs, my automation evaluated more than 1,200 candidate geometries while I balanced simulation runtime with accuracy and breadth of search. I experimented with different optimizer decision tree, probe, and step behavior, reward and penalty criteria, mesh resolutions, and optimizer variables/parameterizations. Ultimately, I chose 14 variables, including the heights of upper and lower sections, the attachment leading and trailing edge positions, and the chord and its offset of the endplate at ½, ¾, and full upper height, and the ½ and full lower extension section.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/Endplate%20optimization/Endplate_1.png" | relative_url }}" alt="Endplate geometry from the optimization run before the roughness correction" loading="lazy">
  </div>
  <figcaption><em>Pre-roughness-increment run, produced near-final baseline/seed geometry</em></figcaption>
</figure>

## Surface Roughness

The smooth-wall simulations did not account for the surface roughness of the basswood endplates. Without a roughness correction, the optimizer could favor larger designs without accounting for their additional viscous drag.

Direct rough-wall simulations took too long for repeated optimization runs on the available hardware. Instead, I used an approximation[^roughness] for the added viscous drag using a skin-friction correlation and the endplate’s exposed wetted area given by
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>Δ</mi><msub><mrow><mi>C</mi></mrow><mrow><mi>D</mi><mo>,</mo><mi>v</mi><mi>i</mi><mi>s</mi><mi>c</mi></mrow></msub><mo>=</mo><mrow><mo>(</mo><mrow><msubsup><mrow><mi>C</mi></mrow><mrow><mi>f</mi><mo>,</mo><mi>L</mi></mrow><mrow><mi>r</mi><mi>o</mi><mi>u</mi><mi>g</mi><mi>h</mi></mrow></msubsup><mo>-</mo><msubsup><mrow><mi>C</mi></mrow><mrow><mi>f</mi><mo>,</mo><mi>L</mi></mrow><mrow><mi>s</mi><mi>m</mi><mi>o</mi><mi>o</mi><mi>t</mi><mi>h</mi></mrow></msubsup></mrow><mo>)</mo></mrow><mfrac><mrow><msub><mrow><mi>A</mi></mrow><mrow><mi>w</mi><mi>e</mi><mi>t</mi><mi>t</mi><mi>e</mi><mi>d</mi><mo>,</mo><mi> </mi><mi>e</mi><mi>n</mi><mi>d</mi><mi>p</mi><mi>l</mi><mi>a</mi><mi>t</mi><mi>e</mi><mi>s</mi></mrow></msub></mrow><mrow><msub><mrow><mi>S</mi></mrow><mrow><mi>r</mi><mi>e</mi><mi>f</mi></mrow></msub></mrow></mfrac></math>

Where
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msubsup><mrow><mi>C</mi></mrow><mrow><mi>f</mi><mo>,</mo><mi>L</mi></mrow><mrow><mi>r</mi><mi>o</mi><mi>u</mi><mi>g</mi><mi>h</mi></mrow></msubsup><mo>≈</mo><msup><mrow><mrow><mo>[</mo><mrow><mn>2.635</mn><mo>+</mo><mn>0.618</mn><mi>l</mi><mi>n</mi><mrow><mo>(</mo><mrow><mfrac><mrow><mi>L</mi></mrow><mrow><msub><mrow><mi>k</mi></mrow><mrow><mi>s</mi></mrow></msub></mrow></mfrac></mrow><mo>)</mo></mrow></mrow><mo>]</mo></mrow></mrow><mrow><mo>-</mo><mn>2.57</mn></mrow></msup></math>

and <math xmlns="http://www.w3.org/1998/Math/MathML"><msubsup><mrow><mi>C</mi></mrow><mrow><mi>f</mi><mo>,</mo><mi>L</mi></mrow><mrow><mi>s</mi><mi>m</mi><mi>o</mi><mi>o</mi><mi>t</mi><mi>h</mi></mrow></msubsup></math> is the isolated coefficient of friction of only the smooth endplate measured by Fluent, and L is the longitudinal length of the endplate at its centroid, and <i>k</i><sub>s</sub> = 0.5 mm, a high estimate for the sand-grain roughness of basswood.

The large <i>k</i><sub>s</sub> adding additional penalty on area I deemed acceptable because the solutions generated by the pre-roughness-increment optimizer had generated designs on the large end of manufacturable and structurally feasible designs.

## Final Refinement & Result

<figure class="project-figure">
  <div class="project-figure-images project-figure-design-pair">
    <img src="{{ "/assets/images/Endplate%20optimization/Endplate_2.png" | relative_url }}" alt="Final endplate geometry and simulated lift and drag coefficients" loading="lazy">
    <img src="{{ "/assets/images/Endplate%20optimization/Endplate_2.1.jpg" | relative_url }}" alt="Basswood endplate attached to the wing while the epoxy sets" loading="lazy">
  </div>
  <figcaption><em>Final Design - Design Iteration 1 (epoxy still setting)</em></figcaption>
</figure>

Once gradient ascent stopped producing meaningful improvements, I switched to a simpler optimizer, which tested changes to each geometry variable in both directions and applied improvements as they were found.

Because geometry changes also changed the mesh, I treated differences within approximately 0.02 in predicted lift-to-drag ratio as within the mesh sensitivity of the analysis. I built a GUI to adjust the geometry’s control points and fillet radii, allowing me to refine near-equivalent designs using engineering judgment.

I brought the selected geometry into SolidWorks and created the final profile using splines along the leading and trailing edges. The endplates were then laser-cut and attached to the wing.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/Endplate%20optimization/Endplate_3.png" | relative_url }}" alt="ANSYS Fluent streamlines at the wingtip without an endplate" loading="lazy">
    <img src="{{ "/assets/images/Endplate%20optimization/Endplate_3.1.png" | relative_url }}" alt="ANSYS Fluent streamlines at the wingtip with the final endplate" loading="lazy">
  </div>
  <figcaption><em>Simulated wingtip vortices without and with endplate</em></figcaption>
</figure>

The final design is simulated to increase the wing’s net lift by 11.4%, when subtracting their minimal added weight of 0.24 lbs. The additional lift is valuable because this year’s competition awards more points for carrying a heavier sensor payload. The endplates offer this substantial benefit with minimal material cost and manufacturing time. They were manufactured and first flight-tested on the team’s first aircraft iteration on November 8, 2026.

[^roughness]: Whitmore, S. A., & Moes, T. R. (1999). A base drag reduction experiment on the X-33 LASRE flight program. NASA/TM-1999-206575.
