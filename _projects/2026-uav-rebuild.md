---
layout: project
title: UAV Rebuild with GPS-Denied Navigation
description: Ongoing Independent Project
sort_date: 2026-11-01
project_date: "Nov 2026 - Present"
technologies:
  - Solidworks
  - Flow5
  - 3D-Printing
  - Avionics

featured: false   # change to true to always show this project on your home page
image: /assets/images/uav-rebuild/thumbnail-fixed.jpg
imagealt: Rebuilt fixed-wing UAV
show_hero: false
---

[View original UAV project]({{ "/projects/2026-fixed-wing-autonomous-uav/" | relative_url }})

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav-rebuild/rebuild-1.png?v=2" | relative_url }}" alt="Rebuilt fixed-wing UAV" loading="lazy">
  </div>
</figure>

## Goal:

Restore and improve my fixed-wing UAV to flight-ready, then use it as a platform to test autonomous navigation in GPS-denied conditions.

I plan to use onboard NVIDIA Jetson Orin and a local AI model to identify discrete geographic features, such as road junctions, from camera images and cross-reference them with preloaded satellite imagery. Combine with prior position and velocity, inertial measurement unit data, and altitude data to determine aircraft position.

## Airframe Rebuild:

I recovered usable components from my crashed UAV. Most of the expensive components, including essentially all electronics, survived.

<figure class="project-figure rebuild-tail">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav-rebuild/rebuild-2.png?v=2" | relative_url }}" alt="Rebuilt UAV tail assembly" loading="lazy">
    <img src="{{ "/assets/images/uav-rebuild/rebuild-2.1.png?v=2" | relative_url }}" alt="3D-printed tail attachment" loading="lazy">
  </div>
</figure>

I simplified the airframe by switching to a single-boom design with a conventional tail. I reused the one undamaged boom and made the new horizontal stabilizer from sections of the original. I built a new vertical stabilizer and designed a 3D-printed part to connect and reinforce the junction at the boom attachment. The part also includes a journal bearing for a tail landing gear.

I designed and 3D-printed a new fuselage. The boom connects directly to the rear, and the motor is mounted at the front in tractor configuration. The new digital camera is mounted underneath the fuselage, facing the ground. An aluminum bracket secures a new main landing gear pairing to the fuselage, for a taildragger configuration with the rear gear.

<figure class="project-figure rebuild-wing">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav-rebuild/rebuild-3.png" | relative_url }}?v=2" alt="Rebuilt aircraft wing and fuselage" loading="lazy">
  </div>
</figure>

I joined the two surviving outer wing sections with minor modifications to form the new wing rather than rebuilding the center segment. the new wing attaches to the fuselage with stretched rubber bands.

<div class="rebuild-clear"></div>

## Electronics:

The rebuilt UAV retains most of the original electronics including the receiver, flight controller, servos, and powertrain, however I selected a new, lighter 3,300 mAh battery.

The digital camera connects to the Jetson Orin, which can communicate with the flight controller by UART. The Jetson’s processing power is necessary to run an AI feature-identification model locally, and combined with data from the FC’s barometer, IMU, and prior position data, theoretically output an updated pair of position coordinates.

<figure class="project-figure">
  <div class="project-figure-images">
    <div class="rebuild-electronics-pair">
      <div><img src="{{ "/assets/images/uav-rebuild/rebuild-4.png?v=2" | relative_url }}" alt="Rebuilt UAV electronics" loading="lazy"></div>
      <div><img src="{{ "/assets/images/uav-rebuild/rebuild-4.1.png?v=2" | relative_url }}" alt="Jetson and camera installation" loading="lazy"></div>
    </div>
  </div>
</figure>

## Next Steps:

Poor weather and high winds prevented me from testing the rebuilt airframe before returning to college at the end of my Thanksgiving break. In the meantime, I am developing navigation software and image-identification model, so I can test the navigation capabilities as well as the aircraft in late December.

<figure class="project-figure">
  <div class="project-figure-images">
    <img src="{{ "/assets/images/uav-rebuild/rebuild-5.png" | relative_url }}" alt="Map showing identified geographic features for GPS-denied navigation" loading="lazy">
  </div>
</figure>
