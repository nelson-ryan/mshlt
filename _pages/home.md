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
        src="{{ '/images/home/artemis.jpg' | relative_url }}"
        title="Felis catus artemis"
        alt="Felis catus artemis"
        loading="lazy"
    >
</div>

<div
    class="callout callout-info"
    markdown="0"
    style="font-size: .9em; font-style: italic;"
>
<a style="font-weight:400"
href="https://www.gutenberg.org/files/1998/1998-h/1998-h.htm#link2H_4_0004"
title="Nietzsche, Thus Spake Zarathustra (tr. Thomas Common)"
aria-label="Source: Nietzsche, Thus Spake Zarathustra"
>
{% include icon.html name="quote" class="callout-icon" %}
When Zarathustra was thirty years old, he left his home and the lake of his
home, and went into the mountains.
There he enjoyed his spirit and solitude, and for ten years did not weary of it.
But at last his heart changed,—and rising one morning with the rosy dawn,
he went before the sun, and spake thus unto it:
</a>
</div>

## About me

In the capacity of a Computational Linguist, my interests primarily lie in
vector space, an unanticipated affinity that arose after beginning a project
in [distributional semantics](/portfolio/convector/), which in turn applied
directly to my internship project of
[building a temporal topic model](/portfolio/dirtopic/).

Presently, I am actively seeking a role in which to apply and expand my
experience with NLP, vector semantics and machine learning,
including neural models.
If you or someone you know are hiring for a role that fits my skills&mdash;or
if you are aware of such an opportunity&mdash;please reach out to me at
[{{ site.email }}](mailto:{{site.email}}).

My entry into NLP and Computational Linguistics was a return to the domain of
Linguistics, long before which I focused on theoretical morphosyntax in the
paradigm of Distributed Morphology, with an emphasis on
[Malagasy](/papers/malagasy/).

During an intervening period of three-fifths of one-score years,
I worked as some form of data analyst in a variety of industries, in which I
found opportunity to learn and apply programming skills to the benefit of my
role in those positions. An early such position used VBA and SQL, where I
also leveraged R for some projects. In later positions I began moving to
Python, a bit of JavaScript in one role, and I held a position at a company
where requirements were such that I used SQL and Powershell exclusively.

I have become an ardently zealous user of (Neo)vim.

In a similar spirit, I undertook personal programming projects, including
[an endeavor to retrieve and parse](/portfolio/asofterworld/)
the content of the concluded webcomic-adjacent art project
[A Softer World](https://asofterworld.com/), with which I have no affiliation.
I also developed a project to monitor the well-being and health of my cat
by tracking and plotting her weight and her litter box usage in
[whiskr](/portfolio/whiskr/), written in R.

In the latest two years of this period, my role was nominally that of a
database administrator, while much of my work was in creating scripts and
utilities to support internal systems.

I then chose to further my development skills within my familiar affinity of
Linguistics; thus I returned to the University of Arizona in the HLT program,
thereby rejoining my new career path with my Linguistics background.

In the capacity of a mass of mushy neurons piloting a skeleton wrapped in meat,
I find enjoyment in my cat, philosophy, and the absence of extreme heat.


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



