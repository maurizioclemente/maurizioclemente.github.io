---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a computational engineer and researcher working on the modeling and optimization of engineering systems. My research links physics-based component models to system-level optimal design, with performance, cost, and environmental impact as objectives. To keep coupled design problems computationally tractable, I combine convex reformulations, surrogate models, and dedicated optimization algorithms.

I studied aerospace engineering at Politecnico di Torino. At the end of my Bachelor's, as an intern in the space division of SITAEL S.p.A., I worked on the preliminary design of a multipurpose minisatellite, the topic of my BSc thesis, and supported the vibration testing of [ESEO](https://www.esa.int/Education/ESEO/About_ESEO_-_the_European_Student_Earth_Orbiter), the European Student Earth Orbiter of the European Space Agency. In the student teams of the university, I planned a water impact test on the hull of a replica of the S.55 seaplane and worked on a solar simulator for CubeSat testing. During my last year of Master, I was a research intern at the NASA Jet Propulsion Laboratory, where I wrote my thesis on modeling the human cardiovascular system in microgravity.

In my PhD at [Eindhoven University of Technology](https://www.tue.nl/en/), I brought this modeling background to electric mobility. I developed optimization methods for the concurrent design of the powertrains of electric vehicle families, which reduce the upfront cost of electric vehicles, a major barrier to their adoption, through product platform design and economies of scale. At the same time, I developed quantitative methods to evaluate the emissions of production chains, so that transportation electrification genuinely contributes to environmental objectives.

As a Visiting Scholar at the [Center for Automotive Research](https://car.osu.edu/) of The Ohio State University, I then turned to solid-state batteries, whose performance, safety, durability, and cost depend on tightly coupled electrochemical, thermal, and mechanical phenomena. In collaboration with Ford, our team embedded reduced-order, physics-informed surrogate models in a multi-physics framework for cell design optimization, and the high computational cost of each simulation led me to develop an optimizer for expensive objective functions. Along this path, modeling and simulation grew into numerical optimization and the management of complex, coupled design problems, which I now combine in scalable computational methods for the design of next-generation engineering systems.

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
