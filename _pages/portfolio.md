---
title: "Portfolio"
layout: page
permalink: /portfolio/
---

# Projects

{% for project in site.data.portfolio %}
<div class="portfolio-card">
<img src="{{ project.image | relative_url }}" class="portfolio-thumb" height="200" alt="{{ project.name }}">
<div class="portfolio-body">
<h2 class="portfolio-title">{{ project.name }}</h2>
<p class="portfolio-desc">{{ project.description }}</p>
</div>
</div>
{% endfor %}

{% unless site.data.portfolio.size > 0 %}
<p class="text-muted">No projects listed yet. Add entries to <code>_data/portfolio.yml</code>.</p>
{% endunless %}
