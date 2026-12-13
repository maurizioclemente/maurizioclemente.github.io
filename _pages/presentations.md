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
  {%- for y in (2020..2030) reversed %}
  {%- assign in_year = site.data.talks | where: "year", y %}
  {%- for t in in_year %}
    <tr>
      <td>{{ t.year }}</td>
      <td>{{ t.institution }}<br><small>{{ t.country }}</small></td>
      <td>{{ t.title }}{% if t.note %} <small>({{ t.note }})</small>{% endif %}</td>
    </tr>
  {%- endfor %}
  {%- endfor %}
  </tbody>
</table>

## Conference presentations

Talks I gave in person on my conference papers, extended abstracts, and short papers. The full references are on the [Publications]({{ "/publications/" | relative_url }}) page.

{% assign presented = site.data.publications | where: "presented", true %}
<table class="data-table">
  <thead>
    <tr><th>Year</th><th>Conference</th><th>Title</th></tr>
  </thead>
  <tbody>
  {%- for y in (2020..2030) reversed %}
  {%- assign in_year = presented | where: "year", y %}
  {%- for p in in_year %}
    <tr>
      <td>{{ p.year }}</td>
      <td>{{ p.venue }}{% if p.location %}<br><small>{{ p.location }}</small>{% elsif p.details and p.type == "abstract" %}<br><small>{{ p.details }}</small>{% endif %}</td>
      <td>{{ p.title }}</td>
    </tr>
  {%- endfor %}
  {%- endfor %}
  </tbody>
</table>
