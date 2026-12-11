---
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign n_j = site.data.publications | where: "type", "journal" | size %}
{% assign n_c = site.data.publications | where: "type", "conference" | size %}
{% assign n_a = site.data.publications | where: "type", "abstract" | size %}
The list below is grouped by publication type and ordered from newest to oldest. Published work comes first, followed by manuscripts under review and in preparation. An up-to-date citation record is available on [Google Scholar]({{ site.author.googlescholar }}) and [ORCID]({{ site.author.orcid }}).

<nav class="page-toc" aria-label="Sections">
  <a href="#journal-articles">Journal articles ({{ n_j }})</a>
  <a href="#conference-papers">Conference papers ({{ n_c }})</a>
  <a href="#extended-abstracts-and-short-papers">Extended abstracts and short papers ({{ n_a }})</a>
  <a href="#phd-thesis">PhD thesis</a>
  <a href="#manuscripts">Manuscripts</a>
</nav>

## Journal articles

{% include pub-list.html type="journal" %}

## Conference papers

Full papers in peer-reviewed conference proceedings.

{% include pub-list.html type="conference" %}

## Extended abstracts and short papers

Peer-reviewed contributions presented at conferences and workshops.

{% include pub-list.html type="abstract" %}

## PhD thesis

{% include pub-list.html type="thesis" %}

## Manuscripts

### Under review

{% include pub-list.html type="submitted" %}

### In preparation

{% include pub-list.html type="preparation" %}
