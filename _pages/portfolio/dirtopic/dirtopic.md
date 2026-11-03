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

 - [ ]  What did you do in this project?  
 - [ ]  What was the goal, and how did you plan to achieve it?  
 - [ ]  What problems did you encounter, and how did you solve them?  
 - [ ]  What libraries or tools did you use?  
   - [x] BERTopic
   - [x] SpaCy
   - [x] HDBSCAN
   - [x] UMAP
   - [x] SQLAlchemy
 - [ ]  What were you able to apply from past courses?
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
[BERTopic](https://maartengr.github.io/BERTopic/index.html) had already
been selected as the basis of the model.
While BERTopic itself had been unfamiliar to me at the time that I began,
my prior experience with vector clustering using
DBSCAN&mdash;in [a project](/portfolio/convector)
that grew as part of LING 582 (Advanced Statistical NLP)&mdash;ended itself
directly to the clustering component of BERTopic.

I inherited a basic outline of such a model, although I still needed to:

* Design the project to ensure extensibility and maintainability
* Assess the appropriateness of BERTopic components
* Calibrate the model
* Create a prominence-over-time visualization


### Design

At the time that I began, it was known that the production model would be
fed from a database, whereas the originally available data was a sample of
the corpus in CSV format. The course LING 508 (Computational Techniques
for Linguists) in particular was instrumental, as it equipped me to understand
how to handle the needed separation of concerns in the design.

I chose a 
[composite-leaf design pattern](https://en.wikipedia.org/wiki/Composite_pattern)
for the corpus in order to allow for drop-in replacements of corpus sources
as well as allowing for additional corpora to be included in the composite
without affecting the API treatment of the corpus as a whole.

Each `Corpus`, then, has components that can be similarly-readily changed:
* `Loader`: Specifies the data source and retrieves therefrom
 * `CsvLoader` : 
 * `DbLoader`: Contains the database connection and query, with subclasses to
 define data-source-specific normalization.
* `Preprocessor` : Performs corpus-type-specific cleaning

<table>
    <tr>
        <th rowspan=3><code>Loader</code></th>
        <td colspan=2><code>CsvLoader</code></td>
    </tr>
    <tr>
        <th rowspan=2><code>DbLoader</code></th>
        <th><code>EmailDbLoader</code></th>
    </tr>
    <tr>
        <td><code>TranscriptDbLoader</code></td>
    </tr>
    <tr>
        <th rowspan=3><code>Preprocessor</code></th>
        <td colspan=2><code>EmailPreprocessor</code></td>
    </tr>
    <tr>
        <td colspan=2><code>TranscriptPreprocessor</code></td>
    </tr>
</table> <br>

halsdfoj

{% include_relative corpora.md %}

#### Preprocessors

The `Preprocessor` also defines `lemmatize()`, which is invariant across
its subclasses, to ensure that the 

#### Loaders

### Modeling

#### HDBSCAN

Computationally-intensive clustering

 - Excluding Probabilities completely eliminated this as a bottleneck

#### Sentence embeddings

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
