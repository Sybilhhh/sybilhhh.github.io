---
layout: archive
title: "Industry Research"
permalink: /projects/
author_profile: true
research_style: true
---

<div class="research-list">
  {% for project in site.data.research_projects %}
    {% include research-card.html item=project project=true heading="h2" %}
  {% endfor %}
</div>
