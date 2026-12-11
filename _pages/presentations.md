---
title: "Presentations"
permalink: /presentations/
author_profile: true
redirect_from:
  - /talks/
---

## Invited talks and seminars

<table class="data-table">
  <thead>
    <tr><th>Year</th><th>Institution</th><th>Topic</th></tr>
  </thead>
  <tbody>
  {%- for t in site.data.talks %}
    <tr>
      <td>{{ t.year }}</td>
      <td>{{ t.institution }}<br><small>{{ t.country }}</small></td>
      <td>{{ t.title }}{% if t.note %} <small>({{ t.note }})</small>{% endif %}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>

## Photos

<div class="photo-grid">
  <figure>
    <a href="{{ "/images/talks/jpl-seminar-2025.jpg" | relative_url }}"><img src="{{ "/images/talks/jpl-seminar-2025.jpg" | relative_url }}" alt="Maurizio Clemente presenting a modeling example at a lectern at NASA JPL." loading="lazy"></a>
    <figcaption>Seminar at the NASA Jet Propulsion Laboratory, Section 345 seminar series, August 2025.</figcaption>
  </figure>
  <figure>
    <a href="{{ "/images/talks/stanford-seminar-2025.jpg" | relative_url }}"><img src="{{ "/images/talks/stanford-seminar-2025.jpg" | relative_url }}" alt="Title slide of the seminar Footprint-aware Electric Vehicle Family Design at Stanford University." loading="lazy"></a>
    <figcaption>Seminar at Stanford University, 13 August 2025.</figcaption>
  </figure>
  <figure>
    <a href="{{ "/images/talks/stanford-seminar-2025-contributions.jpg" | relative_url }}"><img src="{{ "/images/talks/stanford-seminar-2025-contributions.jpg" | relative_url }}" alt="Slide summarizing the contributions of the PhD thesis during the Stanford seminar." loading="lazy"></a>
    <figcaption>Overview of the thesis contributions, Stanford University, August 2025.</figcaption>
  </figure>
  <figure>
    <a href="{{ "/images/talks/phd-defence-2025.jpg" | relative_url }}"><img src="{{ "/images/talks/phd-defence-2025.jpg" | relative_url }}" alt="Group photo of the PhD candidate with the doctorate committee in academic dress." loading="lazy"></a>
    <figcaption>PhD defence at Eindhoven University of Technology, 16 April 2025.</figcaption>
  </figure>
  <figure>
    <a href="{{ "/images/talks/phd-defence-2025-diploma.jpg" | relative_url }}"><img src="{{ "/images/talks/phd-defence-2025-diploma.jpg" | relative_url }}" alt="Maurizio Clemente receiving the PhD diploma." loading="lazy"></a>
    <figcaption>Receiving the PhD diploma, 16 April 2025.</figcaption>
  </figure>
  <figure>
    <a href="{{ "/images/talks/outreach-water-rocket-2026.jpg" | relative_url }}"><img src="{{ "/images/talks/outreach-water-rocket-2026.jpg" | relative_url }}" alt="Students gathered around a table building a water rocket." loading="lazy"></a>
    <figcaption>Water rocket workshop with final-year students at IISS Da Vinci Majorana, January 2026.</figcaption>
  </figure>
  <figure>
    <video src="{{ "/images/talks/outreach-water-rocket-launch.mp4" | relative_url }}" controls muted playsinline preload="metadata"></video>
    <figcaption>Launch of the water rocket built by the students, January 2026.</figcaption>
  </figure>
</div>

## Conference presentations

Talks I gave in person on my conference papers, extended abstracts, and short papers. The full references are on the [Publications]({{ "/publications/" | relative_url }}) page.

{% assign presented = site.data.publications | where: "presented", true %}
<table class="data-table">
  <thead>
    <tr><th>Year</th><th>Conference</th><th>Title</th></tr>
  </thead>
  <tbody>
  {%- for p in presented %}
    <tr>
      <td>{{ p.year }}</td>
      <td>{{ p.venue }}{% if p.details and p.type == "abstract" %}<br><small>{{ p.details }}</small>{% endif %}</td>
      <td>{{ p.title }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>
