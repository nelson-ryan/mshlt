---
title: "Topic Modeling"
layout: page
permalink: /portfolio/davis/
mermaid: true
---

* TOC
{:toc}

# {{ page.title }}

<div class="callout callout-info" markdown="0">
Sure, the police can read your emails,
<br>
but what do you have to hide?
<br>
That was rhetorical. We already know.
</div>


## The Corpus

Primarily emails

Transcripts of some manner of meeting (it doesn't matter what they are)

```python
import chatter
corpus = chatter.Corpus(
    loader = DatabaseLoader(),
    preprocessor = EmailPreprocessor()
)
corpus.load()
corpus.preprocess_docs()
```

{% include_relative corpora.md %}

### Elements

#### Cleaning

Regex

#### Tokenization/Lemmatization

SpaCy

### Composite Design Pattern

Multiple corpora

Testing with CSV to Database


## Modeling

### Computational Hurdles


### HDBSCAN

Computationally-intensive clustering

 - Excluding Probabilities completely eliminated this as a bottleneck

### Sentence embeddings

SentenceTransformer

Doc2Vec? 

### mlflow "sweep"

Higher cluster sizes seem to yield more balanced clusters, whereas lower counts not only result in many small clusters, lower counts also result in the largest clusters being larger.

~~At the higher cluster size that seems more appealing, the cluster *method* (i.e. Excess of Mass versus Leaf) had little effect; Leaf resulted in a bit more, but not much.~~

It's somewhat tempting to look for remote work as a topic. It is represented, which i good, but how *strongly* it should be represented whouldn't really be a motivation here. Instead, it will potentially be a good thing to look for as a trend over time.


### representation
the ngram setting in CountVectorizer only applies to how topics are displayed, not how they are clustered
Add MMR to help clear redundancy


### Change over time

{% include_relative uml.md %}
