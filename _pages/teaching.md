---
title: "Teaching & Supervision"
permalink: /teaching/
author_profile: true
---

## Teaching

Courses at Eindhoven University of Technology.

<table class="data-table">
  <thead>
    <tr><th>Years</th><th>Course</th><th>ECTS</th><th>Role</th></tr>
  </thead>
  <tbody>
  {%- for c in site.data.teaching.courses %}
    <tr>
      <td>{{ c.years }}</td>
      <td>{{ c.course }} <small>({{ c.code }})</small></td>
      <td>{{ c.ects }}</td>
      <td>{{ c.role }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>

### Course material

{% for m in site.data.teaching.materials %}
<div class="material">
  <p><strong>{{ m.title }}</strong> <small>({{ m.course }}, {{ m.year }})</small><br>
  <small>{{ m.authors | replace: "M. Clemente", "<strong>M. Clemente</strong>" }}</small></p>
  <p>{{ m.text }}</p>
  <p class="pub__links"><a class="badge" href="{{ m.file | relative_url }}">PDF</a></p>
</div>
{% endfor %}

Guest lectures and seminars at other institutions are listed under [Presentations]({{ "/presentations/" | relative_url }}).

## Supervision

Students supervised at Eindhoven University of Technology, by graduation year. The EngD students carried out an industrial project with DAF Trucks, and the MSc students of the Automotive Systems Engineering Project (4AT100) wrote individual papers within a project on autonomous trucks in distribution centers; the Erasmus team project is described under [Projects]({{ "/projects/#on-board-photovoltaic-hydrogen-production" | relative_url }}).

<table class="data-table data-table--center">
  <thead>
    <tr><th>Year</th><th>BSc</th><th>MSc</th><th>EngD</th><th>Other</th></tr>
  </thead>
  <tbody>
  {%- for s in site.data.teaching.supervision %}
    <tr>
      <td>{{ s.year }}</td><td>{{ s.bsc }}</td><td>{{ s.msc }}</td><td>{{ s.engd }}</td><td>{{ s.other }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>

### Supervised theses and projects

<table class="data-table">
  <thead>
    <tr><th>Year</th><th>Student</th><th>Title</th></tr>
  </thead>
  <tbody>
  {%- for t in site.data.teaching.theses %}
    <tr>
      <td>{{ t.year }}</td>
      <td>{{ t.students }}<br><small>{{ t.level }}</small></td>
      <td>{{ t.title }}</td>
    </tr>
  {%- endfor %}
  </tbody>
</table>
