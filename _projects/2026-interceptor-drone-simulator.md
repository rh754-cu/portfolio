---
layout: project
title: Interceptor Drone Simulator
description: Ongoing Independent Project
sort_date: 2026-12-26
project_date: "December 2026"
image: /assets/images/aircraft-tracking-simulation/thumbnail.jpg
imagealt: FPV frame
show_hero: false
featured: true
technologies:
  - Simulink
  - GNC
  - AI image models
---

<video controls playsinline preload="metadata" poster="{{ "/assets/images/aircraft-tracking-simulation/thumbnail.jpg" | relative_url }}" style="display: block; width: 100%; height: auto;">
  <source src="{{ "/assets/videos/aircraft-tracking-simulation.mp4" | relative_url }}" type="video/mp4">
</video>

## Image Model

I trained an AI model on real and synthetic data of drones. For each frame input, the model outputs a confidence score and the pixel location of the center of a detected drone.

## Guidance Law

The purpose of the guidance law is to output acceleration commands to the autopilot given the image model data, as well as IMU attitude rates and kalman-filtered velocity data from the simulated airframe.

![Guidance law Simulink model]({{ "/assets/images/aircraft-tracking-simulation/guidance-law.png" | relative_url }})

I put together a baseline guidance law using simulink to test and analyze a basic proportional navigation model. Without yaw adjustments (with yaw about the camera boresight and the direction or rotor thrust) and camera panning, the simulated interceptor was prone to oscillation and losing the target in frame.

I used a weight-ablated version of Deepseek V4.1 Flash to write as code, improve, and test the guidance law. I also built a GUI for set up, playback, and analysis of scenarios (target elevation and behavior, framerate, environment, guidance law gain, etc.). I have also set the camera to be able to rotate in about the x axis up to 60º off the center boresight.

## Current steps

I am using this simulator to assess requirements for a real build of an interceptor drone. Using lateral and vertical accelerations, drag coefficient, weight, etc. directly from the simulation to determine more specific electrical and aerodynamic requirements (peak current, motor power, battery mAh etc.).