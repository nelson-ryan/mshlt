---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}<br>{{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">BERTopic</a>
<a href="{{ '/research' | relative_url }}" class="chip">Distributional Semantics</a>
<a href="{{ '/research' | relative_url }}" class="chip">Vector Embeddings</a>
<a href="{{ '/research' | relative_url }}" class="chip">Neural Networks</a>
</div>

When Zarathustra was thirty years old, he left his home and the lake of his home, and went into the mountains. There he enjoyed his spirit and solitude, and for ten years did not weary of it. But at last his heart changed,—and rising one morning with the rosy dawn, he went before the sun, and spake thus unto it:

Thou great star! What would be thy happiness if thou hadst not those for whom thou shinest!

<div class="banner-frame" markdown="0">
    <img style="aspect-ratio: 9/1; object-fit: cover; object-position: center 40%"
        src="{{ '/images/artemis.jpg' | relative_url }}"
        alt="Felis catus Artemis"
        loading="lazy"
    >
</div>

## About me

Let's see, I hail from Waterdeep, the City of Splendours.
I'm a wizard of considerable acclaim, and scholar of exceptional accomplishment.
I have a cat, a library, and a weakness for a good glass of wine.
And if the mood takes me, I'm known to try my hand at poetry.
There.

<div class="code-frame">
```python
from absurd import Boulder
import antigravity
class Sisyphus:
  """ Il faut imaginer Sisyphe heuruex """
  def __init__(self, boulder: Boulder):
    self._roll(boulder)
  def _roll(self, boulder: Boulder):
        self._roll(boulder)
################################################################################
```
<div class="code-caption">
Check me out.
</div>
</div>


```python
def hello():
    print("heyoooo")
```

<div class="banner-frame" markdown="0">
    <img
        src="{{ '/images/whiskr.png' | relative_url }}"
        alt="whiskr plot"
        width="1400"
        height="449"
        loading="lazy"
    >
    <div class="banner-caption">
    I wonder if the new litterbox being lower is a result of her tendency to
    use it more in the mornings.
    </div>
</div>

<div class="callout callout-success" markdown="0">
<p>At the beginning, the universe was created. This made many people very angry and has been widely regarded as a bad move.</p>
</div>


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<!-- <p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p> -->
</div>
{% endif %}



