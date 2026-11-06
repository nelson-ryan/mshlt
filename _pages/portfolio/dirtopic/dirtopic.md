---
title: "DIRTopic"
layout: page
permalink: /portfolio/dirtopic/
mermaid: true
---

* TOC
{:toc}

<div class="callout callout-info" markdown="0">
{% include icon.html name="quote" class="callout-icon" %}
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=1213">
My dream is to create a masterpiece
<br>
that nobody ruins by understanding it.
</a>
</div>

<div class="callout callout-info" markdown="0">
{% include icon.html name="quote" class="callout-icon" %}
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=415">
If you repeat a word again and again
<br>
it loses its meaning.
<br>
Apparently this also works with heartbreak.
</a>
</div>

# <a href="{{ site.links.github }}/{{ page.title }}">{% include icon.html name="github" %} DIRTopic (<code>ditm</code>) Topic Model</a>

I undertook this project during my internship in 2026 at the very company that 
I had left before beginning the HLT program, at which time the company had
no inkling of undertaking any projects relating to NLP or language modeling.
I had maintained good relations with the company,
which was eager to bring me in to serve as the
primary NLP engineer for the project.

## Goals

The goal of the project was to identify the salient topics among a timestamped
corpus and to identify changes in the topic prominence over time.
The output is presented to a portfolio manager to assess any rises or falls of
such topic prominence such that they might inform approaches to investment
decisions.

Thus the base requirements of the project were:

* Identify topics among the corpus
* Represent changes in topic prominence over time

Additionally, the project needed to be:

* Scalable to new corpora that may be differently formatted  
* Maintainable and extensible
* Accessible by the lay end-user audience

## Approach

At the time that I joined the project, the state-of-the-art
[BERTopic](https://maartengr.github.io/BERTopic/index.html)
{% cite grootendorst2022 --file references %}
had already been selected as the basis of the model.
While BERTopic itself had been unfamiliar to me at the time that I began,
my prior experience with vector clustering using
DBSCAN&mdash;in [a project](/portfolio/convector)
that grew as part of LING 582 (Advanced Statistical NLP)&mdash;lent itself
directly to the clustering component of BERTopic.

I inherited a basic outline of such a model, although I still needed to:

* Design the project to ensure extensibility and maintainability
* Assess the suitability of BERTopic components
* Calibrate the model
* Create a prominence-over-time visualization

While I was the expert in the room&mdash;so to speak&mdash;on language modeling,
I met regularly with team members and stakeholders
(daily and weekly, respectively) to consult on the progress of the project.

## Corpus

At the time that I began, it was known that the production model would be
fed from a database holding the corpus. It was also expected that the corpus
would be expanded to different sources; the original corpus source considered
was composed of company-internal emails, but there were discussions of also
incorporating meeting transcripts. At the onset, however, the data available
was a limited sample of emails in CSV format.

The course LING 508 (Computational Techniques
for Linguists) in particular was instrumental, as it equipped me to understand
how to handle the needed separation of concerns in the design.

I built a 
[composite-leaf design pattern](https://en.wikipedia.org/wiki/Composite_pattern)
for the corpus in order to allow for drop-in replacements of corpus sources
as well as allowing for additional corpora to be included in the composite
without affecting the API treatment of the corpus as a whole.

Each `Corpus`, then, has components that can be similarly readily changed:
* `Loader`: Abstract Class. Specifies the data source and retrieves therefrom
  * `CsvLoader`: Reads from a given path and normalizes columns. Email-specific,
 used in early testing, adaptable if needed.
  * `DbLoader`: Abstract Class. Contains the SQLAlchemy connection and query,
with subclasses to define relevant tables and data-source-specific normalization.
     * `EmailDbLoader`
     * `TranscriptDbLoader`
* `Preprocessor`: Abstract Class. Performs corpus-type-specific cleaning.
Performs tokenization/lemmatization.
  * `EmailPreprocessor`
  * `TranscriptPreprocessor`

The `Corpus` contains a check to ensure the `Loader` and `Preprocessor`
match for content type.

{% include_relative corpora.md %}

A more exhaustive UML diagram is provided at the [bottom of this page](#appendix-uml).

### Preprocessing

One function of `Preprocessor` is to clean corpus documents of various
formatting and uninformative text. This is achieved primarily through
regex, and I inherited much of the email-cleaning regex at the time that I
began, though I later amended it. Once transcripts were introduced, we were
fortunate in that they are consistently formatted, which made it
straightforward to strip them of text signalling interlocutors and of
the moderator's sections, which are uninformative.

The `Preprocessor` also holds a SpaCy pipeline&mdash;used for tokenization
and lemmatization&mdash;as a class attribute of the parent class (thus only
one SpaCy model is loaded).

`Preprocessor.lemmatize()` is defined in the parent class
to ensure that the same process is applied to all corpora.
In addition to splitting documents on sentences
(discussed [below](#sentence-embeddings)), tokenizing, lemmatizing,
and excluding stop words and select NER tags,
a filter of custom stop words is applied, which is defined in `.nlp_filters`
of the module. 

There were attempts, prior to my start, to build stop words from email
senders and recipients, although this added a lot of complexity and was
likely redundant with excluding `PERSON` NER tags; thus it was abandoned.
The custom stop word list remained to mitigate topics forming from common
and uninformative words.

At my start it had also been decided, somewhat arbitrarily,
to exclude `ORG` and `GPE` NER tags.
While my intuition was that these would be informative for the model's purpose,
the filter remained in place until late in development. After
consulting with the stakeholder and testing the output, I removed this
exclusion.

Given that the use of SpaCy's model was not dependent on its pretrained
vectors, `en_core_web_sm` is used. Motivated by computational performance,
`parser` is excluded and replaced with `sentencizer`:

```python
    NLP = spacy.load(config.SPACY_MODEL, exclude = [ "parser" ])
    NLP.add_pipe("sentencizer")
```

After lemmatization, the `Corpus` also has a `min_tokens` parameter, which
filters documents below a certain threshold,
thereby excluding very short documents whose vectors may be saturated by
a single token (when set to 2). Under consideration that emails tend to
be comprised of short messages, this was kept low.
The transcript corpus' `min_tokens` was set a bit higher,
both due to consideration that spoken sentences in a formal setting would
be less constrained and due to the transcript corpus being far larger
than anticipated, which presented memory constraints (setting this
from 2 to 4 removed about 13% of documents without inviting concern
for a loss in meaningful documents).

## BERTopic 

My very first task&mdash;even before officially starting the internship
role&mdash;was to become familiar with BERTopic. It was in this capacity that
I was uniquely qualified to manage this project; that is, through the course
of the HLT program, I had become sufficiently familiar with underlying
concepts related to those used in BERTopic
(DBSCAN, vector embeddings, transformer embeddings, machine learning, TF-IDF)
to handle the model in an informed manner.

The `bertopic` Python package is built with a number of defaults that can be
used "out of the box," with the caveat that even some defaults
(namely UMAP dimensionality-reduction) are prepared in advance and fed to the
model. This separation was held, whereas we mostly kept the BERTopic
default algorithms.

To facilitate tuning hyperparameters of the model,
I used `mlflow` to track metrics and output from parameter sweeps.
The metric of evaluation was subjective review of the topics' labels,
distribution, and representation in output plots,
discussed [below](#visualization).
I have previous experience with `wandb` (Weights and Biases), a useful tool
in running sweeps for neural networks; here, I determined `mlflow` offers
similar utility suited to this project.

Below, I discuss the more notable components and the
considerations made while calibrating them.

### Sentence embeddings

The `bertopic` default for generating sentence embeddings
is `SentenceTransformers` with the model `all-MiniLM-L6-v2`.
While I saw no impetus to deviate from this, it was a deliberate decision
to feed the embedding model the lemmatized form of the documents
rather than the unaltered text.

The reason for this was empirical. While I had seen it suggested that
a transformer embedding model, being trained on natural language,
would more accurately represent the meaning of the original documents,
testing revealed that the output of the model showed clusters
that were more focused on sentiment than content. By contrast, using
lemmatized documents resulted in clear content labels. Thus, we used the
latter because it was more suitable to our needs.

`SentenceTransformers` also served to help motivate the decision to split
the corpus sources into sentence-level documents before embedding
and clustering. This was an early consideration that I had, based on
concerns about inconsistent corpus-document size and about
the vectors of long documents being semantically diluted.

The model `all-MiniLM-L6-v2` has a maximum input token length of 256 tokens,
where any tokens beyond that would have been silently discarded and lost
from the model. This would have been especially problematic in the Transcripts
corpus, where file sizes vastly exceed this. Thus, all documents in the
model were split on sentences. A natural consequence of this is a much
greater number of document vectors.

### UMAP

UMAP {% cite mhm2020 --file references %} is the default algorithm of
dimensionality-reduction in BERTopic, a necessary step because HDBSCAN
is adversely affected by the curse of dimensionality
while `all-MiniLM-L6-v2` outputs vectors of dimensionality 384.

We settled on UMAP's hyperparameters via experimentation and subjective
evaluation with `mlflow`.

One noteworthy change was to set UMAP's initialization to PCA, from the
default spectral initialization.
This was motivated by memory limitations after introducing the sizable
transcript corpus, leading to UMAP's spectral eigen-decomposition meeting
memory limits. Using PCA initialization avoided this without presenting
adverse effects on model performance.


### HDBSCAN

The clustering algorithm is the means by which documents are grouped into
semantically-similar clusters, and is thus how topic groups are identified.
BERTopic uses HDBSCAN {% cite malzer2020 --file references %}
by default, due to its ability to handle clusters of varying densities.

At the onset, clustering presented a major computational bottleneck;
a single run&mdash;on the original small corpus sample without splitting
documents on sentences&mdash;took well over 24 hours on our hardware.
This bottleneck was entirely eliminated by setting `HDBSCAN`'s `prediction_data`
and `BERTopic`'s `calculate_probabilities`
(which is dependent on the former) to `False`.
These were originally included as motivated by the stakeholder's curiosity,
but were unneeded for the final model.

The primary parameters for calibrating HDBSCAN were:

  * `min_cluster_size`: The intuitive parameter; it sets the minimum size of a
  final cluster and is a major lever in the resulting clusters. We tested a
  number of possible values and experimented with setting it as a proportion of
  corpus size. Generally, larger `min_cluster_size` resulted in more
  attractive topics.

  * `min_samples`: The minimum number of neighbors to constitute a core point,
  defaults to the value of `min_cluster_size`.
  High values resulted in an excess of memory usage when building the
  neighbor array.
  After raising `min_cluster_size` and keeping this parameter low,
  memory concerns were mitigated while producing reasonable topic clusters.

  * `cluster_selection_epsilon`: A setting that allows merging of cluster
  regions, this served to mitigate overly-granular clusters when
  `min_cluster_size` was relatively small. After switching to a high
  `min_cluster_size` and low `min_samples`, values higher than 0.0 resulted
  in topics that were too general.

  * `cluster_selection_method`: Dictates treatment of HDBSCAN's hierarchical
  cluster tree. `"eom"` (Excess of Mass) generally resulted in large, broad
  topics while `"leaf"` kept desirable specificity.

### Topic Labels

An innovation of BERTopic is c-TF-IDF (class-based TF-IDF),
a modification of TF-IDF that treats clusters (topics) as individual documents,
thus identifying the words that
most characterize those topics in relation to others.

The only modification to defaults here was to set
`reduce_frequent_words`, which, as the name implies, lessens the prominence
of words that appear commonly throughout the corpus but are not stop words.
This had a favorable effect on the labels generated.

Additionally, many labels ended up with some redundancy.
Adding Maximal Marginal Relevance as a Representation Model helped to
reduce such redundancy, though the effect was not as apparent as
`reduce_frequent_words`. As different `diversity` values are low-stakes,
they were not deeply explored.

## Visualization

### Clusters

In early stages of the project, the 2-dimensional spatial plot provided by
`BERTopic.visualize_documents()` was useful in demonstrating to the
stakeholder the effects of HDBSCAN clustering.
As the project progressed and these effects were already clear,
the computational and time cost of
an additional UMAP reduction to 2 dimensions outweighed any benefit.
This became especially true after the time visualization, discussed below,
was introduced.
As such, the 2-dimensional plot was removed and is not included here.

A simple bar plot, meanwhile, conveys much of the same information in an
arguably more straightforward representation, with minimal cost.

Below is an example of the topic-size distribution from a late test model.
For confidentiality, topic labels have been removed from the tooltips
for each bar.

<div class="plot-frame" markdown="0">
<iframe data-expand
    src="{{ '/plots/topic_sizes.html' | relative_url }}"
    title="Topic sizes bar plot"
    width="100%" height="350" loading="lazy"
></iframe>
</div>

### Topics over time

Aside from the topic model itself, the project had the goal of presenting
how these topics become more or less prominent over time.

While `bertopic` includes a `visualize_topics_over_time()` plot,
it is not well-suited to this project.
It primarily concerns how the words used within a given topic may change
over time, which is not a concern here.
Meanwhile, the included visualization plots raw frequency,
which is problematic because large topics dominate.

Much to my begrudging chagrin&mdash;but at the encouragement of my
employer&mdash;the superpowered search-engine known as Claude produced a
suggestion for an alternative: to borrow from
[Monroe et al. (2008)](#mcq2008)
{% nocite mcq2008 --file references %}
to use a log-odds ratio with an informative Dirichlet prior.
I thus reviewed the paper and the appropriateness of the application of
this method to the goals of the project. Claude produced this
calculation and the visualization.

While the *Fightin' Words* paper concerned identifying words' prominence
between separate corpora, this adaptation of that method compares
a topic's share in a period to its own baseline of *k* preceding periods.
Comparing a topic's share rather than raw counts helps to
mitigate the effect of quiet periods, while the comparison of a topic
to itself helps to represent that topic's own change.

Because the share is relative to the entire corpus in the same period,
drops in other topics could result in an apparent increase in a given topic,
and vice-versa. This seems appropriate, as such shifts reflect the attention
and priority given to those topics.

The Monroe et al. calculation produces a *z*-score for each topic's share
relative to its baseline. To determine which topics are flagged,
`ditm.viz.topic_changes` (which stands alone as a product of Claude)
sets a threshold by generating `n_perm` random shuffles of topic labels and
keeping the most extreme |*z*| per permutation, setting the threshold at the
`level` quantile of those highest random scores.

Then those flagged topic cells are plotted according to the strength of their
log-odds ratio (in either direction; red indicates a rise and blue indicates
a fall), resulting in a plot representing topic prominence over time.

Below is a sample timescale visualization. For compactness, only the top
20 topic changes are shown. For confidentiality, topic labels have been
removed; however, I am at liberty to highlight a topic whose prominence
was expected and served as an indication of the visualization working as
intended: The top rows, seeing a sharp increase in prominence in early 2020,
represent topics relating to the pandemic, vaccination, and remote work.

<div class="plot-frame" markdown="0">
<iframe data-expand
    src="{{ '/plots/timeviz.html' | relative_url }}"
    title="Topic prominence over time heatmap"
    width="100%" height="350" loading="lazy"
></iframe>
</div>

## Other Challenges

### Computational Hurdles

Computational limitations characterized the main difficulties during the
course of the project, though none proved to be a great detriment.

The first was the original processing time, where the clustering
of the original corpus sample of a few thousand emails
took longer than a full day.
This run-time alone was not a tremendous practical problem for a model
that would be run only once per month or quarter, but would have been
insurmountable after adding the full corpus, as that run-time would
increase as much as quadratically with the number of documents
(an effect I had previously encountered with [convector](/portfolio/convector)
and DBSCAN).

Removing HDBSCAN's probability calculations, however, reduced the clustering to
minutes. Thus the longest-running stages of the model were generating
sentence embeddings from `all-MiniLM-L6-v2` and reducing the dimensionality
with UMAP, running a few hours in total for the final corpus,
with the latter being the longer.

The addition of transcripts increased the corpus size more than anticipated;
while they were expected to be a small addition relative to the email corpus,
the size exceeded emails substantially.
As a result, processing hit memory limits at multiple stages: UMAP and HDBSCAN.

Means of resolution for this were:
 * To simply reduce the time period
on which the model was built. While the original request was to begin in
2007, around the start of the Great Financial Crisis, a more recent
time frame did not raise concern from the stakeholder;
the investment realm "has a short memory."  
 * To use PCA in UMAP's initialization, thereby avoiding costly spectral
 decomposition calculations with no adverse effect.  
 * To reduce `min_samples` in HDBSCAN while raising `min_cluster_size` to
 keep reasonable topic clusters. This prevented the HDBSCAN neighbor array
 from overfilling memory and crashing.

A breakthrough occurred entirely by accident. While intending to force errors
from a high `min_samples` value, I unwittingly set it to `1` alongside a very
high `min_cluster_size`, which resulted in very reasonable topic
clusters&mdash;a surprise when I had been previously hesitant to set it very low
after initial calibration used the `HDBSCAN` default of using the same
value as `min_cluster_size`. This led to another round of calibration sweeps
with `mlflow`.

Thus, the model was capable of using the original query period starting in
2007; however, the transcript corpus did not cover this entire timeframe,
motivating the decision to use a query period of roughly 12 years.
Again, the investment realm "has a short memory."


## Future of the Project

The model will be rebuilt anew on a recurring basis, using a rolling
query period. The corpus is expected to remain fairly stable, mitigating
concerns about drift;
in case of such drift, some hyperparameters may need adjustment.
Overall the model appeared very resilient to small changes, though I
documented the model with guidelines on recalibration.
The same applies should they add further corpus sources with new
`Loader` and `Preprocessor` subclasses.

`mlflow` is likely to be kept, but not for a secondary purpose that it has
served during development: an end-user portal to view the output.
For this purpose, the team is exploring Streamlit, a data-app platform, to
allow for a more interactive means for users to inspect the topics.
Regardless of the platform, the future goal is to provide a means to quickly
and easily view specific source documents that comprise the topics.

To this end, I built the corpus pipeline
to return primary keys from the database, such that original full documents
may be directly queried from the database, as well as returning the
cleaned-but-unlemmatized sentence-level documents that comprise topics.

## Appendix: UML

{% include_relative uml.md %}


## References

{% bibliography --cited --file references %}
