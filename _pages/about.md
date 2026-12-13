---
layout: archive
permalink: /
title: "Yuyang He"
author_profile: true
research_style: true
redirect_from:
  - /about/
---

<section class="research-intro" aria-labelledby="research-intro-title">
  <h2 id="research-intro-title">AI Researcher · PhD in Statistics</h2>
  <p>I’m an AI researcher at Huawei AI Lab working on multimodal understanding and generation, streaming video models, and efficient inference.</p>
  <p>I received my PhD in Statistics from The Chinese University of Hong Kong in 2025, advised by Professor Xinyuan Song. My doctoral research focused on Bayesian models for multivariate, longitudinal, and time-to-event data.</p>
  <div class="research-links">
    <a class="research-link" href="{{ '/publications/' | relative_url }}">Publications <span aria-hidden="true">→</span></a>
    {% if site.author.googlescholar %}
    <a class="research-link" href="{{ site.author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a>
    {% endif %}
  </div>
</section>

<section class="research-group" aria-labelledby="featured-projects">
  <div class="research-group__header">
    <h2 class="research-group__title" id="featured-projects">Featured projects</h2>
    <a class="research-text-link" href="{{ '/projects/' | relative_url }}">All projects <span aria-hidden="true">→</span></a>
  </div>
  <div class="research-list">
    {% for project in site.data.research_projects %}
      {% include research-card.html item=project project=true %}
    {% endfor %}
  </div>
</section>
