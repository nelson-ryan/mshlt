---
title: "Topic Modeling"
layout: page
permalink: /portfolio/dirtopic/
mermaid: true
---

* TOC
{:toc}

# {{ page.title }}

<div class="callout callout-info" markdown="0"><a style="font-weight:400" href="https://asofterworld.com/index.php?id=871">
Sure, the police can read your emails,
<br>
but what do you have to hide?
<br>
That was rhetorical. We already know.
</a></div>

This is the project that I undertook during my internship in 2026.

## Goals

The goal of the project was to identify the salient topics among internal
correspondece and identify changes in the topic prominence over time, such
as to bring the attention of a portfolio manager to the rising prominence of
topics that may be relevant to investment decisions.

Thus the base requirements of the project were:

* Identify topics among the corpus
* Represent changes in topic prominence over time

Additionally, the project needed to be

* Scalable to new corpora that may be differently formatted  
* Maintainable and extensible
* Accessible by the audience of non-technical users

At the time that I joined the project, the state-of-the-art
[BERTopic](https://maartengr.github.io/BERTopic/index.html) had already
been selected as the basis of the model.
[My prior experience with vector clustering](/portfolio/convector) lended itself
directly to the clustering component of BERTopic.

## The Corpus

Primarily emails

Transcripts of some manner of meeting (it doesn't matter what they are)

```python
import dirtopic
corpus = dirtopic.Corpus(
    loader = EmailDbLoader(),
    preprocessor = EmailPreprocessor()
)
corpus.load()
corpus.preprocess_docs()
```

## Design

## Challenges

### Parameter Decisions

### Memory/Processing Limitations

Difficulties with memory arose when expanding the corpus with more source documents

Clusters seem to motivate a constant, high 

### Elements

{% include_relative corpora.md %}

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

Once the pipeline design was established and flowing into the model,
it became possible to begin reasonably tuning the metrics for the
BERTopic model.
The parameters explored were:

1. `min_cluster_size`:
The primary lever for clustering, 

1. `cluster_selection_epsilon`:
Applies to merge clusters, so has a lesser effect with eom (seems to interact with cluster size; larger cluster sizes already group widely)


------------------------
There's a nice example of the impact of epsilon with student housing.
A run with n*.0004 min_cluster_size, leaf cluster_method, and 0.1 epsilon
had a "student housing" cluster that was the largest topic there.
Meanwhile, the run that differed only in having 0.0 espilon had the student
housing cluster much lower, but related topics (granted, one related to "campus"
was the only I was able to identify) was separate

------------------------



Higher cluster sizes seem to yield more balanced clusters, whereas lower counts not only result in many small clusters, lower counts also result in the largest clusters being larger.

~~At the higher cluster size that seems more appealing, the cluster *method* (i.e. Excess of Mass versus Leaf) had little effect; Leaf resulted in a bit more, but not much.~~

It's somewhat tempting to look for remote work as a topic. It is represented, which i good, but how *strongly* it should be represented whouldn't really be a motivation here. Instead, it will potentially be a good thing to look for as a trend over time.


### representation
the ngram setting in CountVectorizer only applies to how topics are displayed, not how they are clustered
Surely the same applies to `reduce_frequent_words` which I want leave on for everything

Add MMR to help clear redundancy, as well, but the effect is not as apparent as `reduce_frequent_words`

### Honing clustering

At high min_cluster_size 3000 with 0.1 eps, notable topics are missing, ~~seemingly due to merging. 495bd (ditm_cluster_testing_20262028) is missing "pandemic" but appears to be part of "work remotely, coronavirus, office week"~~ no because 3000 


### Change over time

The goal is to highlight changes in topic prominence.

{% cite mcq2008 --file references %};


The temporal-change information touted by BERTopic primarily concerns how the
words used within a given topic may change over time.
Meanwhile, the visualization plots frequency over time.
Terminological changes over time are not easily represented visually, but BERTopic
adds this as on-hover displays in the visualization that it provides.

For our purposes, this is likely overkill, doing a lot of work that we wouldn't use.
(Side note: There may well be potential for it, but **baby steps**)

Using frequency&mdash;or *relative* frequency&mdash;over time can be done more directly. Although--- the deeper html features are 

alpha0 serves to stop zeros from breaking the math

{% include_relative uml.md %}


## References

{% bibliography --cited --file references %}
