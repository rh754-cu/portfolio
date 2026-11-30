---
layout: project
title: Autonomous Fixed-Wing UAV
sort_date: 2026-05-01
project_date: "May – August 2026"
description: Independent Project
technologies:
  - Fusion 360
  - Flow5
  - 3D-Printing
  - Avionics
  
featured: false
image: /assets/images/uav/UAV_1.jpg
imagealt: Completed twin-boom fixed-wing UAV
show_hero: false
---

[View UAV rebuild project]({{ "/projects/2026-uav-rebuild/" | relative_url }})

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_1.jpg" | relative_url }}" alt="Completed twin-boom fixed-wing UAV">
  </div>
</figure>

**Weight:** 5.79 lbs  
**Wingspan:** 90 in  
**Cruise Speed:** 27 mph  
**Cost:** $447.55

## Goal & Overview:

I designed, built, and flight-tested a twin-boom autonomous fixed-wing UAV as an independent summer project. The aircraft was designed for both autonomous and first-person-view flight, with an endurance goal of at least 30 minutes and/or flight distance of at least 10 miles. I worked within a $500 materials budget, with a final cost of $447.55.

## Design & Build:

### Initial Specs

I used a modular design to permit many iterations of parts. It was necessary that many critical parts were not permanently joined by adhesives, which may otherwise have been a more simple joining method.

I used the stall speed equation for initial specifications for weight and wing area:
{: .project-equation-intro}

<math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mrow><mi>V</mi></mrow><mrow><mi>S</mi><mi>t</mi><mi>a</mi><mi>l</mi><mi>l</mi></mrow></msub><mo>=</mo><msqrt><mfrac><mrow><mn>2</mn><mi>W</mi></mrow><mrow><mi>ρ</mi><mi>S</mi><msub><mrow><mi>C</mi></mrow><mrow><mi>L</mi><mo>,</mo><mi>m</mi><mi>a</mi><mi>x</mi></mrow></msub></mrow></mfrac></msqrt></math>

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_2.png" | relative_url }}" alt="Stall-speed sizing plot for wing area and weight" loading="lazy">
  </div>
  <figcaption><em>Solutions for S = 980 in<sup>2</sup> shown in orange</em></figcaption>
</figure>

For a balanced aspect ratio of ~8.25, a sizable wing area, and easier manufacturing with my 20x30 in foam boards, I chose a wing made up of 3 sections, each 30 in long, with a chord of approximately 11 in. (S ≈ 980 in<sup>2</sup>).

From these values and the length of my booms the dimensions for rear stabilizer (horizontal and vertical components) were selected by tail volume coefficients 0.46 and 0.07, respectively.

### Airframe & Aerodynamics

To form the center wing section, I folded a tape-laminated foam board skin over spacers surrounding the spar, approximating a Clark Y airfoil. By the time I made the outer wing sections, I assisted this process with 3D-printed ribs, which also served to prevent spars from telescoping beyond their intended positions.

<figure class="project-figure">
  <div class="project-figure-images">
    <div class="row g-2 align-items-center">
      <div class="col-5"><img src="{{ "/assets/images/uav/UAV_3.jpg" | relative_url }}" alt="Center wing section under construction" loading="lazy"></div>
      <div class="col-7"><img src="{{ "/assets/images/uav/UAV_3.1.jpg" | relative_url }}" alt="Outer wing section under construction" loading="lazy"></div>
    </div>
    <img src="{{ "/assets/images/uav/UAV_3.2.png" | relative_url }}" alt="Wing construction detail" loading="lazy">
    <img src="{{ "/assets/images/uav/UAV_3.3.jpg" | relative_url }}" alt="Assembled wing section" loading="lazy">
  </div>
</figure>

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_4.jpg" | relative_url }}" alt="Scan of the outer wing airfoil section" loading="lazy">
  </div>
  <figcaption><em>Scan of outer wing section, used for Flow5 simulation, as well as modeling wing saddle assembly and winglets.</em></figcaption>
</figure>

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_5.png" | relative_url }}" alt="Flow5 airfoil polars for the flap configurations" loading="lazy">
  </div>
  <figcaption><em>Airfoil (from scan) polars for no-flap, and the flap portions with 0º and 10º deflection, respectively, in key</em></figcaption>
</figure>

Used plane analysis to determine NP, drag and stall characteristics, refine AoA from 2º to 3º, estimate cruise speed, test negative horizontal stabilizer AoAs, different neutral aileron deflections, deciding on 10º. The 3D-printed wing saddle design also allowed for easy alteration of AoA with simple CAD changes and a single new print of sides and lid.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_6.png" | relative_url }}" alt="Aircraft model used for Flow5 analysis" loading="lazy">
  </div>
  <figcaption><em>False horizontal stabilizer position recommended by Flow5 documentation for more accurate data, fuselage model also not representative of final design</em></figcaption>
</figure>

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_7.png" | relative_url }}" alt="Flow5 results for the earlier winglet geometry" loading="lazy">
  </div>
  <figcaption><em>These results used an earlier winglet model whose chord did not extend to the flap trailing edge. As a result, I suspect the downward translation of CL/CD curves as θ increases is less severe in reality</em></figcaption>
</figure>

### Center of Gravity & 3D-Prints

From the neutral point determined by the Flow5 analyses, the airframe's measured weight and center of gravity, and the weight of the motor + motormount, the static margin (and thus passive pitch stability) of the UAV could be essentially described by a function of 2 variables: the cutoff of the rear end of the fuselage tube to position the motormount, and the advance of the battery position beyond the front end of the fuselage tube. (Where the static margin is the longitudinal difference of the resultant CoG and the established neutral point, as a fraction of the mean aerodynamic chord (MAC)).

It was clear that I would need a longer nose than expected to accommodate a more forward battery position to align with a reasonable CoG solution. (W/ rear cutoff = 5 in)

The final iteration of the nose design:

- Secured in place battery (5.4 in length) with end 5.05 in ahead of fuselage tube front, permitting easy removal or change of position
- Mounted camera, permitting lens focusing without any disassembly
- Mounted castering nose landing gear
- Included a drag-reducing fairing
- Allowed easy detachment from fuselage by unscrewing 3 bolts.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_8.png" | relative_url }}" alt="CAD model of the nose with three battery positions" loading="lazy">
  </div>
  <figcaption><em>The three lock &amp; pin positions allow for a reduction in static margin: 13.7% MAC → 12.3% → 10.9%. (Flights made at 13.7%)</em></figcaption>
</figure>

The final iteration of the wing saddle:

- Secured wing at a 3º AoA
- Allowed easy separation of wing and lid by removing longitudinal dowels, for interior access
- Reinforced foam fuselage tube at wing cutout
- Routed air to rear fuselage for ESC cooling
- Mounted ELRS receiver and provided top and bottom eyes for wing & main landing gear tensioners

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_9.png" | relative_url }}" alt="CAD model of the wing saddle assembly" loading="lazy">
  </div>
</figure>

I also designed and 3D-printed the winglets, main landing gear mounts, and rear bulkhead mount in Fusion 360. Most printed components went through three to six design iterations.

<figure class="project-figure">
  <div class="project-figure-images">
    <div class="row g-2 align-items-center">
      <div class="col-4"><img src="{{ "/assets/images/uav/UAV_10.png" | relative_url }}" alt="First of three CAD views of custom printed parts" loading="lazy"></div>
      <div class="col-3"><img src="{{ "/assets/images/uav/UAV_10.1.png" | relative_url }}" alt="Second CAD view of custom printed parts" loading="lazy"></div>
      <div class="col-5"><img src="{{ "/assets/images/uav/UAV_10.2.png" | relative_url }}" alt="Third CAD view of custom printed parts" loading="lazy"></div>
    </div>
  </div>
</figure>

### Electrical & Software

I selected the motor, propeller, and battery using the aircraft’s weight and simulated flight characteristics, then selected an electronic speed controller compatible with the powertrain. I also selected, configured, and tested separate FPV video and ExpressLRS control links.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_11.jpg" | relative_url }}" alt="UAV electronics installation" loading="lazy">
  </div>
</figure>

I learned INAV software to flash and configure the flight controller, including mixer rules, flap operation, serial-port assignments, calibration, on-screen display, and telemetry.

<details class="project-bom">
  <summary>Bill of Materials</summary>
  <div class="project-bom-scroll" role="region" aria-label="Bill of materials table" tabindex="0">
<table aria-label="Bill of materials">
<thead>
  <tr>
    <th scope="col">#</th>
    <th scope="col">Item</th>
    <th scope="col">Spec / Notes</th>
    <th scope="col">Qty</th>
    <th scope="col">Unit Cost</th>
    <th scope="col">Line Cost</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td></td>
    <th colspan="5">AIRFRAME (STRUCTURE)</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Readiboard foam board</td>
    <td>3/16&quot;, fuselage, wings &amp; rear stabilizer</td>
    <td>6</td>
    <td>$1.25</td>
    <td>$7.50</td>
  </tr>
  <tr>
    <td>2</td>
    <td>RMC Carbon fiber tube 12×10 mm</td>
    <td>1 m, center wing spar</td>
    <td>1</td>
    <td>$12.26</td>
    <td>$12.26</td>
  </tr>
  <tr>
    <td>3</td>
    <td>RMC Carbon fiber tube 10×8 mm</td>
    <td>1 m, telescoping outer spars (half-lengths) &amp; twin booms</td>
    <td>3</td>
    <td>$11.60</td>
    <td>$34.80</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Poplar dowels 5/16&quot;</td>
    <td>48&quot;, longitudinal fuselage reinforcement &amp; telescoping outermost spars</td>
    <td>3</td>
    <td>$2.49</td>
    <td>$7.47</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Birch plywood 1/8&quot;</td>
    <td>~14 in², motor-mount bulkhead</td>
    <td>1</td>
    <td>$3.00*</td>
    <td>$3.00*</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Poplar dowels 1/8&quot;</td>
    <td>~8&quot;, wing alignment pins (against twisting)</td>
    <td>2</td>
    <td>$0.60*</td>
    <td>$1.20*</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Scotch Packing tape</td>
    <td>Foam board skin lamination &amp; reinforcement</td>
    <td>2 rolls</td>
    <td>$4.69</td>
    <td>$9.38</td>
  </tr>
  <tr>
    <td>8</td>
    <td>PVC ID card blanks</td>
    <td>Rear-stabilizer reinforcement</td>
    <td>4</td>
    <td>$0.30</td>
    <td>$1.20</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Fishing monofilament</td>
    <td>30 lb test, wing, main gear tensioning and support</td>
    <td>20ft</td>
    <td>$0.013*</td>
    <td>$0.26*</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Glue sticks 1/2&quot;</td>
    <td>Adhesive for fuselage, wings, rear stabilizer &amp; booms</td>
    <td>10</td>
    <td>$0.40*</td>
    <td>$4.00*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">3D-PRINTED PARTS</th>
  </tr>
  <tr>
    <td>11</td>
    <td>Winglets</td>
    <td>PolyLite LW-PLA</td>
    <td>110g</td>
    <td>0.041/g</td>
    <td>$4.51</td>
  </tr>
  <tr>
    <td>12</td>
    <td>Wing saddle</td>
    <td>PolyLite LW-PLA</td>
    <td>96g</td>
    <td>0.041/g</td>
    <td>$3.94</td>
  </tr>
  <tr>
    <td>13</td>
    <td>Outer wing ribs</td>
    <td>PolyLite LW-PLA</td>
    <td>12g</td>
    <td>0.041/g</td>
    <td>$0.49</td>
  </tr>
  <tr>
    <td>14</td>
    <td>Nose</td>
    <td>PolyLite LW-PLA</td>
    <td>111g</td>
    <td>0.041/g</td>
    <td>$4.55</td>
  </tr>
  <tr>
    <td>15</td>
    <td>Battery sled</td>
    <td>PolyLite LW-PLA</td>
    <td>10g</td>
    <td>0.041/g</td>
    <td>$0.41</td>
  </tr>
  <tr>
    <td>16</td>
    <td>Main landing gear mounts</td>
    <td>Bambu Basic PLA</td>
    <td>58g</td>
    <td>0.025/g</td>
    <td>$1.45</td>
  </tr>
  <tr>
    <td>17</td>
    <td>Plywood bulkhead mount</td>
    <td>Bambu Basic PLA</td>
    <td>24g</td>
    <td>0.025/g</td>
    <td>$0.60</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">HARDWARE &amp; FASTENERS (EXCL. BUNDLED FASTENERS)</th>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Landing Gear</th>
  </tr>
  <tr>
    <td>18</td>
    <td>Music wire .055&quot;</td>
    <td>Steel, inserted</td>
    <td>2</td>
    <td>$0.75</td>
    <td>$1.50</td>
  </tr>
  <tr>
    <td>19</td>
    <td>Meccanixity 7mm collar block</td>
    <td>Prevent wheels falling off</td>
    <td>3</td>
    <td>$0.76</td>
    <td>$2.28</td>
  </tr>
  <tr>
    <td>20</td>
    <td>Meccanixity 1.5&quot;/2&quot; pack of 4</td>
    <td>1.5&quot; nose gear, 2× 2&quot; wheels main gear</td>
    <td>1</td>
    <td>$7.99</td>
    <td>$7.99</td>
  </tr>
  <tr>
    <td>21</td>
    <td>M3 Bolts</td>
    <td>12 mm, clamp and arrest 3D-printed main landing gear mounts around booms</td>
    <td>8</td>
    <td>$0.20*</td>
    <td>$1.60*</td>
  </tr>
  <tr>
    <td>22</td>
    <td>M3 Nuts</td>
    <td></td>
    <td>8</td>
    <td>$0.15*</td>
    <td>$1.20*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Nose</th>
  </tr>
  <tr>
    <td>23</td>
    <td>M4 Bolts</td>
    <td>16 mm</td>
    <td>3</td>
    <td>$0.25*</td>
    <td>$0.75*</td>
  </tr>
  <tr>
    <td>24</td>
    <td>M4 Nuts</td>
    <td></td>
    <td>3</td>
    <td>$0.15*</td>
    <td>$0.45*</td>
  </tr>
  <tr>
    <td>25</td>
    <td>Nylon spacers 3/16&quot;</td>
    <td>Sleeve for bolts through foam board fuselage</td>
    <td>3</td>
    <td>$0.20*</td>
    <td>$0.60*</td>
  </tr>
  <tr>
    <td>26</td>
    <td>Zip ties</td>
    <td>~10&quot;, secure battery to battery sled</td>
    <td>2</td>
    <td>$0.10*</td>
    <td>$0.20*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Motor Mount</th>
  </tr>
  <tr>
    <td>27</td>
    <td>M4 Bolts</td>
    <td>20 mm, secure X-mount to plywood bulkhead</td>
    <td>4</td>
    <td>$0.25*</td>
    <td>$1.00*</td>
  </tr>
  <tr>
    <td>28</td>
    <td>M4 Nuts</td>
    <td></td>
    <td>4</td>
    <td>$0.15*</td>
    <td>$0.60*</td>
  </tr>
  <tr>
    <td>29</td>
    <td>M4 Washers</td>
    <td></td>
    <td>4</td>
    <td>$0.10*</td>
    <td>$0.40*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Servo Hardware</th>
  </tr>
  <tr>
    <td>30</td>
    <td>Music wire .055&quot;</td>
    <td>Steel, servo pushrods</td>
    <td>2</td>
    <td>$0.75</td>
    <td>$1.50</td>
  </tr>
  <tr>
    <td>31</td>
    <td>PVC ID card blanks</td>
    <td>Rear-stabilizer reinforcement</td>
    <td>4</td>
    <td>$0.30</td>
    <td>$1.20</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Misc</th>
  </tr>
  <tr>
    <td>32</td>
    <td>Gorilla double-stick mounting tape</td>
    <td>Main gear mount boom clamping &amp; electronics mounting</td>
    <td>12in</td>
    <td>0.300/in*</td>
    <td>$3.60*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">ELECTRONICS</th>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Power Supply &amp; Powertrain</th>
  </tr>
  <tr>
    <td>33</td>
    <td>CNHL 3700mAh 6S LiPo Battery</td>
    <td>40C</td>
    <td>1</td>
    <td>$29.99</td>
    <td>$29.99</td>
  </tr>
  <tr>
    <td>34</td>
    <td>XT60 Parallel Battery Connector</td>
    <td>14 AWG</td>
    <td>1</td>
    <td>$6.99</td>
    <td>$6.99</td>
  </tr>
  <tr>
    <td>35</td>
    <td>XT60 Connector Set</td>
    <td></td>
    <td>1</td>
    <td>$1.79</td>
    <td>$1.79</td>
  </tr>
  <tr>
    <td>36</td>
    <td>HOBBYWING Skywalker 50A 6S ESC</td>
    <td></td>
    <td>0</td>
    <td>$29.99</td>
    <td>$0.00</td>
  </tr>
  <tr>
    <td>37</td>
    <td>Cobra C-3515/18 Brushless Motor</td>
    <td>740 kV, incl. prop adapter &amp; X-mount</td>
    <td>1</td>
    <td>$51.99</td>
    <td>$51.99</td>
  </tr>
  <tr>
    <td>38</td>
    <td>APC 9x4.5E Propeller</td>
    <td>4.3 lbf, max thrust w/ motor</td>
    <td>1</td>
    <td>$3.29</td>
    <td>$3.29</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Computer and Navigation</th>
  </tr>
  <tr>
    <td>39</td>
    <td>Matek F405 Wing V2</td>
    <td>Flight controller</td>
    <td>1</td>
    <td>$89.99</td>
    <td>$89.99</td>
  </tr>
  <tr>
    <td>40</td>
    <td>USB A - Micro cable</td>
    <td>Soldered to FC pads to replace failed USB-C port</td>
    <td>1</td>
    <td>$6.00*</td>
    <td>$6.00*</td>
  </tr>
  <tr>
    <td>41</td>
    <td>BN-220 GLONASS Antenna Module</td>
    <td>GPS module</td>
    <td>1</td>
    <td>$18.07</td>
    <td>$18.07</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Attitude Control</th>
  </tr>
  <tr>
    <td>42</td>
    <td>MG90S 9G Micro Servo</td>
    <td></td>
    <td>4</td>
    <td>$3.20</td>
    <td>$12.80</td>
  </tr>
  <tr>
    <td>43</td>
    <td>Servo Extension Cables 22pcs Set</td>
    <td>Various lengths</td>
    <td>1</td>
    <td>$9.99</td>
    <td>$9.99</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Radio Control</th>
  </tr>
  <tr>
    <td>44</td>
    <td>Radiomaster RP1 V2 ELRS Nano Receiver</td>
    <td></td>
    <td>1</td>
    <td>$22.79</td>
    <td>$22.79</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Video Capture and Relay</th>
  </tr>
  <tr>
    <td>45</td>
    <td>Foxeer Razer Mini V3 FPV Camera</td>
    <td></td>
    <td>1</td>
    <td>$36.99</td>
    <td>$36.99</td>
  </tr>
  <tr>
    <td>46</td>
    <td>AKK X2-Ultimate 5.8GHz VTX</td>
    <td>Video transmitter</td>
    <td>1</td>
    <td>$27.99</td>
    <td>$27.99</td>
  </tr>
  <tr>
    <td>47</td>
    <td>AKK LB2 5.8GHz Four-Leaf Clover VTX Antenna</td>
    <td></td>
    <td>1</td>
    <td>$6.99</td>
    <td>$6.99</td>
  </tr>
  <tr>
    <td></td>
    <td>* estimated or market price of item already owned</td>
    <td></td>
    <td colspan="2"><strong>Total:</strong></td>
    <td><strong>$447.55</strong></td>
  </tr>
</tbody>
</table>
  </div>
</details>

## Flight Testing & Lessons:

During the first takeoff-successful flight-test (after 2 initial, minor setbacks), I was able to take off quickly and circumferentially navigate the boundary of the RC aerodrome field. The UAV demonstrated strong authority in all axes.

Unfortunately, while transitioning to piloting by watching my FPV-monitor instead of sightline in preparation for longer range, autonomous testing, I pitched the UAV too far up (max at 21º) for too long. Already slightly rolled right, I believe the right wing stalled, and the ailerons were half as effective or ineffective to counteract further catastrophic roll. This caused rapid loss of altitude and crash.

I believe the primary cause of the crash was pilot error.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_12.png" | relative_url }}" alt="Recorded flight test data" loading="lazy">
  </div>
</figure>

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav/UAV_13.png" | relative_url }}" alt="Flight telemetry showing the stall and impact" loading="lazy">
  </div>
  <figcaption><em>Stall highlighted in red column, impact on dashed red line, also I believe the GPS telemetry is delayed by a few seconds.</em></figcaption>
</figure>

<figure class="project-figure">
  <div class="project-figure-images">
    <div class="row g-2 align-items-center">
      <div class="col-7"><img src="{{ "/assets/images/uav/UAV_14.jpg" | relative_url }}" alt="Damage to the UAV after flight testing" loading="lazy"></div>
      <div class="col-5"><img src="{{ "/assets/images/uav/UAV_14.1.jpg" | relative_url }}" alt="Second view of damage to the UAV" loading="lazy"></div>
    </div>
  </div>
</figure>

<details class="project-bom">
  <summary>Estimated Repair Materials and Costs</summary>
  <div class="project-bom-scroll" role="region" aria-label="Estimated repair materials and costs table" tabindex="0">
<table aria-label="Estimated repair materials and costs">
<thead>
  <tr>
    <th scope="col">#</th>
    <th scope="col">Item</th>
    <th scope="col">Spec / Notes</th>
    <th scope="col">Qty</th>
    <th scope="col">Unit Cost</th>
    <th scope="col">Line Cost</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td></td>
    <th colspan="5">AIRFRAME (STRUCTURE)</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Readiboard foam board</td>
    <td>3/16&quot;, fuselage, wings &amp; rear stabilizer</td>
    <td>2</td>
    <td>$1.25</td>
    <td>$2.50</td>
  </tr>
  <tr>
    <td>2</td>
    <td>RMC Carbon fiber tube 12×10 mm</td>
    <td>1 m, center wing spar</td>
    <td>1</td>
    <td>$12.26</td>
    <td>$12.26</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Poplar dowels 5/16&quot;</td>
    <td>48&quot;, longitudinal fuselage reinforcement &amp; telescoping outermost spars</td>
    <td>2</td>
    <td>$2.49</td>
    <td>$4.98</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Scotch Packing tape</td>
    <td>Foam board skin lamination &amp; reinforcement</td>
    <td>1 rolls</td>
    <td>$4.69</td>
    <td>$4.69</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Fishing monofilament</td>
    <td>30 lb test, wing, main gear tensioning and support</td>
    <td>20ft</td>
    <td>$0.013*</td>
    <td>$0.26*</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Glue sticks 1/2&quot;</td>
    <td>Adhesive for fuselage, wings, rear stabilizer &amp; booms</td>
    <td>5</td>
    <td>$0.40*</td>
    <td>$2.00*</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">3D-PRINTED PARTS</th>
  </tr>
  <tr>
    <td>11</td>
    <td>Winglets</td>
    <td>PolyLite LW-PLA</td>
    <td>55g</td>
    <td>0.041/g</td>
    <td>$2.26</td>
  </tr>
  <tr>
    <td>12</td>
    <td>Wing saddle</td>
    <td>PolyLite LW-PLA</td>
    <td>26g</td>
    <td>0.041/g</td>
    <td>$1.07</td>
  </tr>
  <tr>
    <td>14</td>
    <td>Nose</td>
    <td>PolyLite LW-PLA</td>
    <td>111g</td>
    <td>0.041/g</td>
    <td>$4.55</td>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">HARDWARE &amp; FASTENERS (EXCL. BUNDLED FASTENERS)</th>
  </tr>
  <tr>
    <td></td>
    <th colspan="5">Landing Gear</th>
  </tr>
  <tr>
    <td>20</td>
    <td>Meccanixity 1.5&quot;/2&quot; pack of 4</td>
    <td>1.5&quot; nose gear, 2× 2&quot; wheels main gear</td>
    <td>0.25</td>
    <td>$7.99</td>
    <td>$2.00</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td colspan="2"><strong>Total:</strong></td>
    <td><strong>$36.56</strong></td>
  </tr>
</tbody>
</table>
  </div>
</details>

Because none of the electronics were damaged in the crash, the cost of repair is low. Unfortunately, I was unable to do this and perform more flights after the crash, because I had to leave for my fall semester.

In a rebuild I would look into designing a fully 3D-printed fuselage, which would simplify construction and assembly. I would also certainly use 3D-printed boom carriers on the second wing, perhaps allowing for easy detachment.
