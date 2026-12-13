---
layout: archive
permalink: /
title: "About me"
author_profile: true
research_style: true
redirect_from:
  - /about/
---

I’m an AI researcher at Huawei AI Lab. I received my PhD in Statistics from The Chinese University of Hong Kong in 2025, where I was advised by [Professor Xinyuan Song](https://www.sta.cuhk.edu.hk/xysong/). Before that, I earned a BSc in Statistics and Data Science from Southern University of Science and Technology in 2021.

My current research focuses on multimodal understanding and generation, streaming video models, and efficient inference. My doctoral research focused on Bayesian models for multivariate, longitudinal, and time-to-event data.

**Email** · [yuyanghe@link.cuhk.edu.hk](mailto:yuyanghe@link.cuhk.edu.hk) · [OpenReview](https://openreview.net/profile?id=%7EYuyang_He5)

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
