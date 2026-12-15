---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a computational engineer and researcher working on the modeling and optimization of engineering systems. My research links physics-based component models to system-level optimal design to improve performance, reduce cost, and limit environmental impact. To keep coupled design problems computationally tractable, I combine convex reformulations, surrogate models, and dedicated optimization algorithms.

I studied aerospace engineering at [Politecnico di Torino](https://www.polito.it/en), where I joined student teams working both on the reconstruction of the historic Savoia Marchetti S.55 seaplane and on CubeSat design. At the end of my Bachelor's, as an intern at [SITAEL S.p.A.](https://www.sitael.com/), I worked on the preliminary design of a minisatellite and supported the vibration testing of ESA's ESEO satellite. During my last year of Master, I was a research intern at the [NASA Jet Propulsion Laboratory](https://www.jpl.nasa.gov/), where I modeled the human cardiovascular system in microgravity.

In my PhD at [Eindhoven University of Technology](https://www.tue.nl/en/), I brought this modeling background to electric mobility within NEON, an NWO-funded research program that addresses the energy transition in the Netherlands from an interdisciplinary perspective. I developed optimization methods for the concurrent design of electric vehicle families, which reduce their upfront cost, the main barrier to adoption, through product platform design and economies of scale. In parallel, I developed methods to quantify the emissions of production chains, so that electrification genuinely serves environmental objectives.

As a Visiting Scholar at the [Center for Automotive Research](https://car.osu.edu/) of The Ohio State University, I turned to solid-state batteries, where electrochemical, thermal, and mechanical phenomena are tightly coupled. With Ford, our team embedded physics-informed surrogate models in a multi-physics framework for cell design, and the cost of each simulation led me to develop an optimizer for expensive objectives. Equipped with these tools, I aim to develop scalable computational methods that integrate modeling, simulation, and optimization in the design of next-generation engineering systems.

## Research interests

<ul class="interest-list">
{%- for item in site.data.cv.expertise %}
  <li>{{ item }}</li>
{%- endfor %}
</ul>

## News

<table class="news-table">
  <tbody>
  {%- for n in site.data.news limit: 8 %}
    <tr>
      <th scope="row">{{ n.date }}</th>
      <td>{{ n.text | markdownify | remove: "<p>" | remove: "</p>" }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>

## Selected publications

{% include pub-list.html selected=true layout="figure" %}

<p class="more-link"><a href="{{ "/publications/" | relative_url }}">All publications <i class="fas fa-arrow-right" aria-hidden="true"></i></a></p>
