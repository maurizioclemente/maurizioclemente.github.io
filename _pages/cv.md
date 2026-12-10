---
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% if site.cv_pdf %}
<p><a class="btn btn--primary" href="{{ "/files/" | append: site.cv_pdf | relative_url }}"><i class="fas fa-file-pdf" aria-hidden="true"></i> Download CV (PDF)</a></p>
{% endif %}

## Professional experience

{% for e in site.data.cv.experience %}
<div class="cv-entry">
  <div class="cv-entry__head">
    <span class="cv-entry__title">{{ e.role }}</span>
    <span class="cv-entry__dates">{{ e.dates }}</span>
  </div>
  <div class="cv-entry__org">{{ e.org }} · {{ e.location }}</div>
  {% if e.topic %}<div class="cv-entry__topic">{{ e.topic }}{% if e.supervisor %} · Supervisor: {{ e.supervisor }}{% endif %}</div>{% endif %}
  {% if e.text %}<p>{{ e.text }}</p>{% endif %}
</div>
{% endfor %}

## Education and training

{% for e in site.data.cv.education %}
<div class="cv-entry">
  <div class="cv-entry__head">
    <span class="cv-entry__title">{{ e.degree }}</span>
    <span class="cv-entry__dates">{{ e.dates }}</span>
  </div>
  <div class="cv-entry__org">{{ e.org }} · {{ e.location }}</div>
  {% if e.thesis %}<div class="cv-entry__topic">Thesis: <em>{{ e.thesis }}</em></div>{% endif %}
  {% if e.note %}<div class="cv-entry__topic">{{ e.note }}</div>{% endif %}
  {% if e.text %}<p>{{ e.text }}</p>{% endif %}
</div>
{% endfor %}

## Awards

<ul class="plain-list">
{%- for a in site.data.awards %}
  <li><span class="plain-list__year">{{ a.year }}</span> {{ a.title }}</li>
{%- endfor %}
</ul>

## Research expertise

<ul class="interest-list">
{%- for item in site.data.cv.expertise %}
  <li>{{ item }}</li>
{%- endfor %}
</ul>

## Tools and languages

<div class="cv-columns">
  <div>
    <h3>Tools</h3>
    <ul class="plain-list">
    {%- for t in site.data.cv.tools %}<li>{{ t }}</li>{% endfor %}
    </ul>
  </div>
  <div>
    <h3>Languages</h3>
    <ul class="plain-list">
    {%- for l in site.data.cv.languages %}<li>{{ l }}</li>{% endfor %}
    </ul>
  </div>
</div>

## Academic service

### Committees

<ul class="plain-list">
{%- for c in site.data.cv.service.committees %}<li>{{ c }}</li>{% endfor %}
</ul>

### Reviewer for journals

<ul class="plain-list plain-list--compact">
{%- for c in site.data.cv.service.journals %}<li>{{ c }}</li>{% endfor %}
</ul>

### Reviewer for conferences

<ul class="plain-list plain-list--compact">
{%- for c in site.data.cv.service.conferences %}<li>{{ c }}</li>{% endfor %}
</ul>

## Teaching, supervision, and talks

See [Teaching & Supervision]({{ "/teaching/" | relative_url }}) and [Presentations]({{ "/presentations/" | relative_url }}).

## Publications

{% assign n_j = site.data.publications | where: "type", "journal" | size %}
{% assign n_c = site.data.publications | where: "type", "conference" | size %}
{% assign n_a = site.data.publications | where: "type", "abstract" | size %}
{% assign n_s = site.data.publications | where: "type", "submitted" | size %}
{% assign n_p = site.data.publications | where: "type", "preparation" | size %}
{{ n_j }} journal articles, {{ n_c }} full conference papers, {{ n_a }} extended abstracts and short papers, {{ n_s }} manuscripts under review, and {{ n_p }} in preparation. The full list is on the [Publications]({{ "/publications/" | relative_url }}) page.
