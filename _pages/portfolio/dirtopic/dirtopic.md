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
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=871">
Sure, the police can read your emails,
<br>
but what do you have to hide?
<br>
That was rhetorical. We already know.
</a>
</div>

# <a href="{{ site.links.github }}/{{ page.title }}">{% include icon.html name="github" %} DIRTopic (<code>ditm</code>) Topic Model</a>

I undertook this project during my internship in 2026 at the very company that 
I had left before beginning the HLT program, at which time the company had
no inkling of undertaking any projects relating to NLP. I had maintained good
relations with the company, who was eager to bring me in to serve as the
primary NLP engineer for the project.

 - [x]  What did you do in this project?  
 - [x]  What was the goal, and how did you plan to achieve it?  
 - [ ]  What problems did you encounter, and how did you solve them?  
 - [x]  What libraries or tools did you use?  
   - [x] BERTopic
   - [x] SpaCy
   - [x] HDBSCAN
   - [x] UMAP
   - [x] SQLAlchemy
 - [x]  What were you able to apply from past courses?
   - [x] Design
   - [x] Vector embeddings
 - [ ]  What did you have to learn that was specific to this project?  
   - [ ] Fightin' Words, log-odds z
 - [ ]  What was the state at the completion of the project? Are there future
plans for what your internship host will do with your contributions, or with
this project more generally?  
   - [ ] Rolling query periods (reit has a "short memory")
   - [ ] Streamlit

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
* Accessible by the audience of non-technical users

## Approach

At the time that I joined the project, the state-of-the-art
[BERTopic](https://maartengr.github.io/BERTopic/index.html)
{% cite grootendorst2022 --file references %}
had already been selected as the basis of the model.
While BERTopic itself had been unfamiliar to me at the time that I began,
my prior experience with vector clustering using
DBSCAN&mdash;in [a project](/portfolio/convector)
that grew as part of LING 582 (Advanced Statistical NLP)&mdash;lended itself
directly to the clustering component of BERTopic.

I inherited a basic outline of such a model, although I still needed to:

* Design the project to ensure extensibility and maintainability
* Assess the appropriateness of BERTopic components
* Calibrate the model
* Create a prominence-over-time visualization


### Design

At the time that I began, it was known that the production model would be
fed from a database holding the corpus. It was also expected that the corpus
would be expanded to different sources; the original corpus source considered
was composed of company-internal emails, but there were discussions of also
incorporating meeting transcripts. At the onset, however, the data available
was a limited sample of emails in CSV format.

The course LING 508 (Computational Techniques
for Linguists) in particular was instrumental, as it equipped me to understand
how to handle the needed separation of concerns in the design.

I chose a 
[composite-leaf design pattern](https://en.wikipedia.org/wiki/Composite_pattern)
for the corpus in order to allow for drop-in replacements of corpus sources
as well as allowing for additional corpora to be included in the composite
without affecting the API treatment of the corpus as a whole.

Each `Corpus`, then, has components that can be similarly-readily changed:
* `Loader`: Specifies the data source and retrieves therefrom
  * `CsvLoader`: Reads from a given path and normalizes columns. Email-specific,
 used in early testing, adaptable if needed.
  * `DbLoader`: Contains the SQLAlchemy connection and query, with subclasses to
 define relevant tables and data-source-specific normalization.
     * `EmailDbLoader`
     * `TranscriptDbLoader`
* `Preprocessor` : Performs corpus-type-specific cleaning. Performs tokenization/lemmatization.
  * `EmailPreprocessor`
  * `TranscriptPreprocessor`

The `Corpus` contains a check to ensure the `Loader` and `Preprocessor`
match for content type.

{% include_relative corpora.md %}

#### Preprocessing

One function of `Preprocessor` is to clean corpus documents of various
formatting and uninformative text. This is achieved primarily through
regex, and I inherited much of the email-cleaning regex at the time that I
began, though I later amended it. Once transcripts were introduced, we were
fortunate in that they are consistently formatted, which made it
straightforward to strip it of text signalling interlocutors and of
the moderator's sections, which are uninformative.

The `Preprocessor` also holds a SpaCy pipeline&mdash;used for tokenization
and lemmatization&mdash;as a class attribute of the parent class (thus only
one SpaCy model is loaded).

`Preprocessor.lemmatize()` is defined in the parent class
to ensure that the same process is applied to all corpora.
In addition to splitting documents on sentences, tokenizing, lemmatizing,
and excluding stop words and select NER tags,
a filter of custom stop words is applied, which is defined in `.nlp_filters`
of the module. 

There were attempts, prior to my start, to build stop words from email
senders and recipients, although this added a lot of complexity and was
likely redundant with excluding `PERSON` NER tags; thus it was abandoned.
The custom stop word list remained to mitigate topics forming of common
and uninformative words.

At my start it had also been decided to exclude `ORG` and `GPE` NER tags.
While my intuition was that these would be informative for the purposes of
the model, the filter remained in place until late in development. After
consulting with the stakeholder and testing the output, I removed this
exclusion.

Given that the use of SpaCy's model was not dependent on ites pretrained
vectors, `en_core_web_sm` is used. Motivated by computational performance,
`parser` is excluded and replaced with `sentencizer`:

```python
    NLP = spacy.load(config.SPACY_MODEL, exclude = [ "parser" ])
    NLP.add_pipe("sentencizer")
```


### BERTopic 

My very first task&mdash;even before officially starting the internship
role&mdash;was to become familiar with BERTopic. In was in this capacity that
I was uniquely qualified to manage this project; that is, through the course
of the HLT program, I had become sufficiently familar with underlying
concepts related to those used in BERTopic
(DBSCAN, vector embeddings, transformer embeddings, machine learning, Tf-Idf)
to handle the model in an informed manner.

The `bertopic` Python package is built with a number of defaults that can be
used "out of the box," with the caveat that even some defaults
(namely UMAP dimensionality-reduction) are prepared in advance and fed to the
model; this separation was held, whereas the modular components used were
mostly the BERTopic defaults, while the specific hyperparameters were
calibrated through testing and assessing the results via `mlflow`.

Below, I discuss the more notable components and the considerations
made while calibrating them.

#### Sentence embeddings

The `BERTopic` default for generating sentence embeddings
is `SentenceTransformers` with the model `all-MiniLM-L6-v2`.
While I saw no impetus to deviate from this, it was a deliberate decision
to feed the embedding model the lemmatized form of the documents.

The reason for this was empirical. While I had seen it suggested that
a transformer embedding model, being trained on natural language,
would more accurately represent the meaning of input documents,
testing revealed that the output of the `BERTopic` model showed clusters
that were more focused on sentiment than content. By contrast, using
lemmatized documents resulted in clear content labels. Thus, we used the
latter.

`SentenceTransformers` also served to help motivate the decision to split
the corpus sources into sentence-level documents before embedding
and clustering. This was an early consideration that I had, based on
concerns about inconsistent corpus-document size and about
the semantics of long documents being semantically diluted.

The model `all-MiniLM-L6-v2` has a maximum input token length of 256 tokens,
where any tokens beyond that would have been silently discarded and lost
from the model. This would have been especially problematic in the Transcripts
corpus, where file sizes vastly exceed this. Thus, all documents in the
model were split on sentences. A natural consequence of this is a much
greater number of document vectors.

#### UMAP

UMAP {% cite mhm2020 --file references %} is the default algorithm of
dimensionality-reduction in `BERTopic`.


#### HDBSCAN
{% cite malzer2020 --file references %}

Computationally-intensive clustering

 - Excluding Probabilities completely eliminated this as a bottleneck

### mlflow "sweep"

Once the pipeline design was established and flowing into the model,
it became possible to begin reasonably tuning the metrics for the
BERTopic model.
The parameters explored were:

1. `min_cluster_size`:
The primary lever for clustering, 

1. `cluster_selection_epsilon`:
Applies to merge clusters, so has a lesser effect with eom (seems to interact
with cluster size; larger cluster sizes already group widely)


------------------------
There's a nice example of the impact of epsilon with student housing.
A run with n*.0004 min_cluster_size, leaf cluster_method, and 0.1 epsilon
had a "student housing" cluster that was the largest topic there.
Meanwhile, the run that differed only in having 0.0 espilon had the student
housing cluster much lower, but related topics (granted, one related to "campus"
was the only I was able to identify) was separate

------------------------



Higher cluster sizes seem to yield more balanced clusters, whereas lower counts
not only result in many small clusters, lower counts also result in the largest
clusters being larger.


It's somewhat tempting to look for remote work as a topic. It is represented,
which i good, but how *strongly* it should be represented whouldn't really be a
motivation here. Instead, it will potentially be a good thing to look for as a
trend over time.


### representation
the ngram setting in CountVectorizer only applies to how topics are displayed,
not how they are clustered
Surely the same applies to `reduce_frequent_words` which I want leave on for
everything

Add MMR to help clear redundancy, as well, but the effect is not as apparent as
`reduce_frequent_words`

### Honing clustering

At high min_cluster_size 3000 with 0.1 eps, notable topics are missing,
~~seemingly due to merging. 495bd (ditm_cluster_testing_20262028) is missing
"pandemic" but appears to be part of "work remotely, coronavirus, office week"~~
no because 3000 
### Changes Over Time

## Other Challenges

### Computational Hurdles

Difficulties with memory arose when expanding the corpus with more source
documents

Clusters seem to motivate a constant, high 

#### Cleaning

Regex

#### Tokenization/Lemmatization

SpaCy

### Composite Design Pattern

Multiple corpora

Testing with CSV to Database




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

## Future of the Project

## References

{% bibliography --cited --file references %}
