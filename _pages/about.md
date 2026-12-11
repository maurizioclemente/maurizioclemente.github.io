---
permalink: /
title: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a computational engineer and researcher specializing in the modeling and optimization of complex engineering systems. My research focuses on linking physics-based component models with system-level optimal design, while accounting for performance, economic, and environmental objectives. I develop computationally tractable approaches based on convex reformulations, surrogate models, tailored optimization strategies, and solver-based methods for complex, coupled design problems.

I trained as an aerospace engineer at Politecnico di Torino, and my MSc thesis, carried out at the NASA Jet Propulsion Laboratory, modeled the human cardiovascular system in microgravity. During my PhD at [Eindhoven University of Technology](https://www.tue.nl/en/), I brought the same modeling and optimization tools to electric mobility and applied them to the concurrent design of electric vehicle powertrains, where design choices set both the cost of a vehicle and its life-cycle emissions. As a Visiting Scholar at the [Center for Automotive Research](https://car.osu.edu/) of The Ohio State University, I extended this perspective to multi-physics modeling and optimization of solid-state batteries. I am particularly interested in developing scalable computational methods that integrate modeling, simulation, and optimization for the high-performance design of next-generation engineering systems.

I am currently looking for research positions in academia and industry. My [CV]({{ "/cv/" | relative_url }}) lists my experience, and I am happy to be contacted by [email](mailto:{{ site.author.email }}).

<div class="interests--mobile" markdown="1">

## Research interests

<ul class="interest-list">
{%- for item in site.data.cv.expertise %}
  <li>{{ item }}</li>
{%- endfor %}
</ul>

</div>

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

{% include pub-list.html selected=true %}

<p class="more-link"><a href="{{ "/publications/" | relative_url }}">All publications <i class="fas fa-arrow-right" aria-hidden="true"></i></a></p>
