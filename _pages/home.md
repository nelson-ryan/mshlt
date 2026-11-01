---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}<br>{{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/portfolio' | relative_url }}" class="chip">Distributional Semantics</a>
<a href="{{ '/portfolio' | relative_url }}" class="chip">Vector Embeddings</a>
<a href="{{ '/portfolio' | relative_url }}" class="chip">Neural Networks</a>
<a href="{{ '/portfolio' | relative_url }}" class="chip">Semantic Matching</a>
<a href="{{ '/portfolio' | relative_url }}" class="chip">BERTopic</a>
</div>

<div class="banner-frame" markdown="0">
    <img data-expand style="aspect-ratio: 12/1; object-fit: cover; object-position: center 40%"
        src="{{ '/images/artemis.jpg' | relative_url }}"
        title="Felis catus Artemis"
        alt="Felis catus Artemis"
        loading="lazy"
    >
</div>

<div
    class="callout callout-info"
    markdown="0"
    style="font-size: .8em; font-style: italic;"
>
When Zarathustra was thirty years old, he left his home and the lake of his
home, and went into the mountains.
There he enjoyed his spirit and solitude, and for ten years did not weary of it.
But at last his heart changed,—and rising one morning with the rosy dawn,
he went before the sun, and spake thus unto it:
</div>

## About me

In the capacity of a Computational Linguist, my interests primarily lie in
vector space, with projects in [distributional semantics](/portfolio/convector/)
and [topic modeling](/portfolio/dirtopic/).

My entry into NLP and Computational Linguistics was a return to the domain of
Linguistics, long before which I focused on theoretical morphosyntax in the
paradigm of Distributed Morphology, with an emphasis on
[Malagasy](/papers/malagasy/).

During an intervening period of three-fifths of one-score years,
I worked in a variety of industries, in which I saw opportunity to learn and
apply programming skills.
I then chose to further those skills within my familiar affinity of Linguistics
and returned to the University of Arizona in the HLT program.

In the capacity of a mass of mushy neurons piloting a skeleton wrapped in meat,
I enjoy other things, too.


```python
from absurd import Boulder
class Sisyphus:
    """ Il faut imaginer Sisyphe heureux """
    def __init__(self, boulder: Boulder):
        self.boulder = boulder
        self._push()
    def _push(self):
        self.boulder.roll()
        self._push()
import antigravity
```


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<!-- <p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p> -->
</div>
{% endif %}



