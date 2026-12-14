---
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign n_j = site.data.publications | where: "type", "journal" | size %}
{% assign n_c = site.data.publications | where: "type", "conference" | size %}
{% assign n_a = site.data.publications | where: "type", "abstract" | size %}
{% assign n_s = site.data.publications | where: "type", "submitted" | size %}
<p class="project-meta"><a href="{{ site.author.googlescholar }}">Google Scholar</a> · <a href="{{ site.author.orcid }}">ORCID</a></p>

<nav class="page-toc" aria-label="Sections">
  <a href="#journal-articles">Journal articles ({{ n_j }})</a>
  <a href="#manuscripts">Manuscripts</a>
  <a href="#conference-papers">Conference papers ({{ n_c }})</a>
  <a href="#extended-abstracts-and-short-papers">Extended abstracts and short papers ({{ n_a }})</a>
  <a href="#theses">Theses</a>
</nav>

## Journal articles

{% include pub-list.html type="journal" %}

## Manuscripts

### Under review

{% include pub-list.html type="submitted" %}

### In preparation

{% assign m_start = n_s | plus: 1 %}
{% include pub-list.html type="preparation" start=m_start %}

## Conference papers

Full papers in peer-reviewed conference proceedings.

{% include pub-list.html type="conference" %}

## Extended abstracts and short papers

Peer-reviewed contributions presented at conferences and workshops.

{% include pub-list.html type="abstract" %}

## Theses

{% include pub-list.html type="thesis" %}
