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

My conference papers, extended abstracts, and short papers are listed on the [Publications]({{ "/publications/" | relative_url }}) page.
