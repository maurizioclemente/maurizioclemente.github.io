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
