---
title: "Projects"
permalink: /projects/
author_profile: true
---

<nav class="page-toc" aria-label="Projects">
  <a href="#solid-state-battery-optimization">Solid-state battery optimization</a>
  <a href="#footprint-aware-electric-vehicle-family-design">Footprint-aware EV family design</a>
  <a href="#neon-research-programme">NEON research programme</a>
  <a href="#on-board-photovoltaic-hydrogen-production">Photovoltaic hydrogen production</a>
  <a href="#hybrid-trucks-with-daf-trucks">Hybrid trucks with DAF Trucks</a>
  <a href="#eccv-control-benchmark-for-sustainable-transportation">ECCV control benchmark</a>
  <a href="#cardiovascular-system-response-to-microgravity">Cardiovascular response to microgravity</a>
  <a href="#team-s55">Team S55</a>
  <a href="#cubesat-team">CubeSat Team</a>
</nav>

## Solid-state battery optimization

<p class="project-meta">2025 to 2026 · Center for Automotive Research, The Ohio State University · Sponsored by Ford · Supervisor: Prof. Marcello Canova</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/ssb-multiscale-framework.png" | relative_url }}" alt="Diagram of the multiscale framework from material properties through microscale simulations and homogenization to a macroscale DFN model.">
  <figcaption>Multiscale framework for solid-state cells: microscale transport, solid mechanics, and thermal simulations provide homogenized properties and morphology surrogates to a macroscale Doyle-Fuller-Newman (DFN) model that predicts voltage, current, stress, and temperature.</figcaption>
</figure>

I developed a multi-physics simulation framework that couples electrochemical and thermo-mechanical models of solid-state cells. Reduced-order and physics-informed surrogates, derived from high-fidelity simulations, are integrated into coupled ODE and PDE battery models to optimize the cell geometry. The computational cost of these models also motivated the development of the [YAPSO]({{ "/software/" | relative_url }}) optimizer.

<p class="pub-list__label">Related publications</p>

{% include pub-list.html theme="battery" %}

## Footprint-aware electric vehicle family design

<p class="project-meta">2021 to 2025 · PhD project, Control Systems Technology, Eindhoven University of Technology · Promotor: Prof. Theo Hofman · Co-promotor: Prof. Mauro Salazar</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/footprint-thesis-overview.png" | relative_url }}" alt="Overview of the PhD thesis: electric powertrain family design and environmental assessment, joined by modeling and optimization.">
  <figcaption>Structure of the PhD thesis: electric powertrain family design and environmental assessment, connected by modeling and optimization. From Clemente, PhD thesis (2025).</figcaption>
</figure>

My PhD thesis addressed the concurrent design of the powertrains of a family of electric vehicles. I developed convex models of electric powertrain components, embedded in second-order cone and semidefinite programming formulations, to solve vehicle family design problems to global optimality. The design objectives include total cost of ownership and life-cycle emissions; to quantify the latter, I studied the greenhouse gas emissions of battery production and of vehicle-integrated photovoltaic systems. The thesis is available from the [TU/e research portal](https://research.tue.nl/en/publications/footprint-aware-electric-vehicle-family-design).

<p class="pub-list__label">Related publications</p>

{% include pub-list.html theme="family" %}
{% include pub-list.html theme="lca" %}

## NEON research programme

<p class="project-meta">2021 to 2025 · New Energy and mobility Outlook for the Netherlands · NWO Crossover programme led by Eindhoven University of Technology</p>

My PhD was part of [NEON](https://neonresearch.nl/), a multidisciplinary programme that aims to accelerate the Dutch transition to sustainable energy and mobility. NEON brings together 32 PhD researchers and 36 partners from academia, industry, and government, organized in four research lines: energy technology, transport and mobility, society, and an integral model that connects them. NWO funded the programme with about 8.5 million euros through its Crossover call. I worked in the work package on electric cars and trucks, led by Prof. Theo Hofman, which develops methods to design and optimize electric powertrains, from light vehicles to buses and trucks. My contribution was the vehicle family design and emission assessment methods described above, which I also presented to industry and the public at NEON events ([Gallery]({{ "/gallery/" | relative_url }})).

## On-board photovoltaic hydrogen production

<p class="project-meta">2025 · Eindhoven University of Technology · IEEE VTS Call for Ideas Finalist</p>

I defined this project on on-board photovoltaic hydrogen production in a fuel cell vehicle and was the daily supervisor of four students from Politecnico di Milano on an Erasmus exchange at TU/e: Alessandro Bollo, Matteo Calzati, Fabio Marghella, and Lorenzo Tedaldi. Prof. Theo Hofman was the faculty mentor. The project was a finalist in the IEEE VTS Call for Ideas *Innovations in Vehicle Propulsion Technologies to Address Climate Change*, and its travel grant of $1,000 enabled the students to present the work to an industrial panel at the IEEE VTS Shift Green Workshop in February 2025.

<figure class="project-figure">
  <img src="{{ "/images/projects/hydrogen-team-shift-green.jpg" | relative_url }}" alt="Group photo of the participants of the IEEE VTS Shift Green Workshop.">
  <figcaption>Participants of the IEEE VTS Shift Green Workshop. Alessandro Bollo, Matteo Calzati, and Fabio Marghella are fourth, fifth, and sixth from the left in the front row.</figcaption>
</figure>

{% include pub-list.html theme="hydrogen" %}

## Hybrid trucks with DAF Trucks

<p class="project-meta">2024 · Eindhoven University of Technology and DAF Trucks · EngD project</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/daf-tco-heatmaps.png" | relative_url }}" alt="Two heat maps of the total cost of ownership of a hybrid truck as a function of motor size and battery size.">
  <figcaption>Total cost of ownership in euros of a hybrid truck for combinations of motor power and battery capacity, with the break-even time in years in parentheses, for two charge strategies over a working week. From the final presentation of the project.</figcaption>
</figure>

Together with Faezeh Pak, I supervised three EngD trainees, D. Akyazi, Y. Phyo, and U. Utkarsh, in a project with DAF Trucks on the total cost of ownership of hybrid trucks. Starting from a Simulink model of a hybrid truck, the team developed a cost analysis tool and evaluated how battery capacity, motor power, charge-depleting and charge-sustaining strategies, charging during the trip, and zero-emission zones affect the total cost of ownership and the break-even time with respect to a diesel truck.

## ECCV control benchmark for sustainable transportation

<p class="project-meta">2023 · IFAC ECCV Control Benchmark for Sustainable Transport, Diploma</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/eccv-team-a-controller.png" | relative_url }}" alt="Block diagram of a bi-level controller with a long-horizon trajectory optimizer and a short-horizon trajectory tracker for a fuel cell truck.">
  <figcaption>Bi-level control architecture of our solution. Adapted from Eriksson et al., <em>Control Engineering Practice</em> (2027).</figcaption>
</figure>

With P. Garg, J. van Kampen, F. Vehlhaber, and M. Vlaswinkel, I developed a solution to the ECCV control benchmark, which concerns the energy management of a fuel cell electric truck. Our bi-level controller optimizes speed, power split, and battery state of charge over the whole mission with a convex second-order cone program, while a short-horizon model predictive controller tracks this reference against disturbances. The solution received a diploma in the competition held at the 2023 IFAC World Congress and is one of the six example solutions presented in a joint paper in *Control Engineering Practice*.

{% include pub-list.html theme="eccv" %}

## Cardiovascular system response to microgravity

<p class="project-meta">2019 to 2020 · NASA Jet Propulsion Laboratory, JPL Visiting Student Research Program · MSc thesis, Politecnico di Torino</p>

<figure class="project-figure">
  <img src="{{ "/images/talks/jpl-internship-2020.jpg" | relative_url }}" alt="Maurizio Clemente in front of the entrance sign of the NASA Jet Propulsion Laboratory.">
  <figcaption>At the NASA Jet Propulsion Laboratory during the JVSRP internship.</figcaption>
</figure>

As a JVSRP intern in the Robotics, Modeling and Simulation group (347D) at JPL, I designed a dynamical cardiovascular model with physiological feedback to study the effects of microgravity. This work formed the basis of my MSc thesis, *Cardiovascular System Modeling and Simulation in Microgravity Conditions*.

## Team S55

<p class="project-meta">2017 to 2020 · Politecnico di Torino · Head of the experimental setup section (2018 to 2019)</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/s55-team.jpg" | relative_url }}" alt="Members of Team S55 at an exhibition stand with models of the S.55 seaplane.">
  <figcaption>Team S55 at an exhibition stand.</figcaption>
</figure>

As head of the experimental setup section, I planned a water impact test on the hull of a replica of the Savoia Marchetti S.55 seaplane to measure the distribution of pressure loads.

## CubeSat Team

<p class="project-meta">2017 to 2019 · Politecnico di Torino</p>

<figure class="project-figure">
  <img src="{{ "/images/projects/cubesat-team-polito.jpg" | relative_url }}" alt="Members of the CubeSat Team of Politecnico di Torino in white team shirts behind a table with CubeSat structures.">
  <figcaption>The CubeSat Team of Politecnico di Torino.</figcaption>
</figure>

I worked on a solar simulator for the CubeSat Advanced Simulation Testbench (CAST), a facility that reproduces the solar vector in laboratory conditions.
