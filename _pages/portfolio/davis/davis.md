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


This is the place where I put everything I didn't think to keep track of

## The Corpus

```python
################################################################################
```


Primarily emails

Transcripts of some manner of meeting (it doesn't matter what they are)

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


### representation
the ngram setting in CountVectorizer only applies to how topics are displayed, not how they are clustered

{% include_relative uml.md %}
