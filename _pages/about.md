---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a computational engineer and researcher working on the modeling and optimization of engineering systems. My research links physics-based component models to system-level optimal design, with performance, cost, and environmental impact as objectives. To keep coupled design problems computationally tractable, I combine convex reformulations, surrogate models, and dedicated optimization algorithms.

I studied aerospace engineering at Politecnico di Torino. During an internship in the space division of SITAEL S.p.A., I worked on the preliminary design of a multipurpose minisatellite, the topic of my BSc thesis, and supported the vibration testing of [ESEO](https://www.esa.int/Education/ESEO/About_ESEO_-_the_European_Student_Earth_Orbiter), the European Student Earth Orbiter of the European Space Agency. I spent the last year of my MSc as a research intern at the NASA Jet Propulsion Laboratory, where I wrote my thesis on modeling the human cardiovascular system in microgravity.

During my PhD at [Eindhoven University of Technology](https://www.tue.nl/en/), I brought my modeling background to electric mobility and developed optimization methods to design the powertrains of electric vehicle families concurrently, since these design choices set both the cost of a vehicle and its life-cycle emissions. After my PhD, as a Visiting Scholar at the [Center for Automotive Research](https://car.osu.edu/) of The Ohio State University, I extended this approach to the multi-physics modeling and optimization of solid-state batteries. Across these projects, I develop scalable computational methods that integrate modeling, simulation, and optimization in the design of next-generation engineering systems.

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
