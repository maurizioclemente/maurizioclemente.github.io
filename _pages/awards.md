---
title: "Awards"
permalink: /awards/
author_profile: true
---

{% for a in site.data.awards %}
<div class="award">
  <div class="award__year">{{ a.year }}</div>
  <div class="award__body">
    <h3>{{ a.title }}</h3>
    {% if a.description %}{{ a.description | markdownify }}{% endif %}
  </div>
</div>
{% endfor %}
