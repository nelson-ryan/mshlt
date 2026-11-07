---
title: "Portfolio"
layout: page
permalink: /portfolio/
---

# Projects

<div class="portfolio-grid">

{% for project in site.data.portfolio %}
{% capture thumbpath %}/images/portfolio/{{ project.image }}{% endcapture %}
<div
    class="portfolio-card">
<a
    href="{{ '/portfolio/' | append: project.urlname | relative_url }}"
    class="portfolio-thumb-link"
    >
<img
    src="{{ thumbpath | relative_url }}" class="portfolio-thumb" height="200"
    alt="{{ project.name }}">
</a>
<div class="portfolio-body">
<h2 class="portfolio-title">
<a
    href="{{ '/portfolio/' | append: project.urlname | relative_url }}"
    >{{ project.name }}
</a>
<a href="{{ site.links.github }}/{{ project.repo }}" class="icon-link" title="{{ project.repo }}" >
{% include icon.html name="github" %}
</a>
</h2>
<p class="portfolio-desc">{{ project.description }}</p>
</div>
</div>
{% endfor %}

</div>

{% unless site.data.portfolio.size > 0 %}
<p class="text-muted">No projects listed yet. Add entries to <code>_data/portfolio.yml</code>.</p>
{% endunless %}
