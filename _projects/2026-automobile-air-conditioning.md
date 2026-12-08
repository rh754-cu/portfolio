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

