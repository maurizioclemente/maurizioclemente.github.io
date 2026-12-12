---
title: "Software"
permalink: /software/
author_profile: true
---

## YAPSO: Yet Another Particle Swarm Optimization

<p class="project-meta"><i class="fab fa-github" aria-hidden="true"></i> <a href="https://github.com/YAPSO-team/YAPSO">github.com/YAPSO-team/YAPSO</a> · Python · Open source</p>

<div class="justify" markdown="1">

YAPSO is an open-source Python implementation of particle swarm optimization for problems in which every evaluation of the objective function is expensive. I developed it at the Center for Automotive Research of The Ohio State University to optimize the design of solid-state battery cells, where a single evaluation requires a multi-physics simulation.

Standard particle swarm optimization pulls the swarm towards the best point sampled so far and discards the information carried by all other evaluations. YAPSO fits an *n*-dimensional quadratic surrogate through the best-performing sampled points and uses the minimum of this surrogate as the attractor of the swarm. Fitting the surrogate requires the solution of a linear system, and its minimum is computed analytically, so the attractor needs no additional evaluations of the objective function. In the first iterations, the surrogate approximates the global landscape of the objective; as the swarm converges, it approximates the local behavior near the optimum.

<figure class="project-figure project-figure--fit">
  <img src="{{ "/images/projects/yapso-attractor.png" | relative_url }}" alt="Velocity update of a particle, pulled towards its own best point and towards the minimizer of a quadratic surrogate.">
  <figcaption>Velocity update of particle <em>i</em> at iteration <em>k</em>: the global best is replaced by the minimizer <em>P<sup>k</sup></em> of a quadratic surrogate fitted through the best sampled points. Adapted from Clemente and Canova, ACC 2026.</figcaption>
</figure>

In a benchmark study with 400 independent runs per test function, the quadratic surrogate attractor outperformed the standard algorithm on every function tested, with the largest improvement on quasi-convex functions.

</div>

### Related publications

{% include pub-list.html theme="optimization" %}
