---
title: "convector"
layout: page
permalink: /portfolio/convector/
---

* TOC
{:toc}

<style>
  [data-bs-theme="dark"] .logo-light,
  :root:not([data-bs-theme="dark"]) .logo-dark { display: none; }
</style>

<div class="callout callout-info" markdown="0">
{% include icon.html name="quote" class="callout-icon" %}
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=1217">
I used to say I missed you after just a weekend,
<br>
like a child learning to talk,
<br>
who calls every cat a tiger.
</a>
</div>

# <a href="{{ site.links.github }}/{{ page.title }}">{% include icon.html name="github" %} <code>{{ page.title }}</code></a><br><small><small>Looking for Connections in All the Wrong Places</small></small>

The concept for this project began in a very basic form as part of
LING 508 (Computational Techniques for Linguists), later becoming a bit more
developed as a project for LING 582 (Advanced Statistical NLP).

<a href="{{ site.links.github }}/{{ page.title }}">{% include icon.html name="github" %} {{ site.links.github }}/{{ page.title }}</a>

## Goal and Background

Ultimately, the core goal of the project is to create an automated solver
for the New York Times Games Connections puzzle.

Connections is a daily puzzle that presents the user with 16
items—generally individual words or short phrases—on 16 "cards" that the user is
challenged to group into four categories of four cards according to unspecified
commonalities within each category.
Most commonly, said commonalities are semantic, often specifically words that
appear within some given context.

The words presented are often deliberately chosen for their ambiguity,
providing misdirection as part of the challenge.
Even so, there is always only one possible solution.

For example, in the puzzle dated 2025-10-15,
'PINTO' and 'LIMA' may refer to types of beans, whereas the
correct groupings are Ford models and NATO phonetic letters.
Similarly, 'GOLF' is a model of car, but the only possible solution to
the whole puzzle requires it be grouped with 'LIMA'.

<img data-expand
alt="Connections solution example"
src="{{ '/images/convector/connections_solved.svg' | relative_url }}">


### <span style="font-family: var(--font-mono)">connector</span>

[{% include icon.html name="github" %}
The original form of the project]({{ site.links.github }}/connector)
was fairly simplistic. The relevant components were:

 * Retrieval of puzzle information for a given date directly from NYT Games' API
 * Retrieval of [Stanford GloVe embeddings](https://nlp.stanford.edu/projects/glove)
 stored in a local MySQL database
 * size-constrained k-means grouping of the GloVe vectors

This version had a number of shortcomings.
Perhaps the most notable, which `convector` aimed to resolve, was that
the GloVe embeddings combined all senses of any given word. That is,
because the vector of 'MUSTANG' combined both the car and the horse, that vector
would not be as close to the vector of 'PINTO' as if both vectors only
represented the cars. Because of this, a prerequisite for
solving the puzzle must be to felicitously represent not only the words
themselves, but each distinct possible meaning of the words.

Thus the goal of `convector` became to:

1. Disambiguate the words on the puzzle cards
1. Group the words according to the nearest *possible* meanings between them

### Thurnbauer et al.

Meanwhile, {% nocite thurnbauer2023 --file references %}
[Thurnbauer et al. (2023)](#thurnbauer2023)
present a method of unsupervised
word-disambiguation by means of density-based clustering (DBSCAN) based on
a given target word's context in a corpus.

Their approach involved training a CBOW model on the German Wikipedia, then
using that model to create context vectors from the sum of the token vectors
for each word's context (k = 5). Those context vectors, representing every
occurrence for each word, were then clustered with DBSCAN to produce clusters
representing the distinct senses of a given word. They tuned the DBSCAN model
per word with a grid search over &epsilon; and minimum samples against
a custom metric combining cluster count, silhouette score, &epsilon;, and
noise ratio.

Then they labeled each cluster centroid, representing a distinct sense of
the given word, according to the closest word vectors in each of Word2Vec's
"input" and "output" vector matrices; these two comparisons yielded labels
that reflected words of similar type/function and of thematic similarity,
respectively.

## Approach

I adapted a somewhat simplified version of Thurnbauer et al.'s
word-disambiguation method to the task of the Connections solver.
That is, I roughly recreated the word-disambiguation process and used the
resulting cluster centroids as the basis for grouping words
within any given Connections puzzle.

Upon request, Matthias Thurnbauer graciously shared the code used for the
published paper. While it relied on their own trained model and
various local files, I had no expectation to use their particular model
(not only because it used the German Wikipedia).
This left me to devise the preprocessing of Wikipedia and training of
the CBOW model.

To this end, I largely followed what Thurnbauer et al. described in their paper.
That is, I also used Wikipedia as a corpus&mdash;albeit the English one.
Similarly, I followed their lead in using spaCy for preprocessing and CBOW
with a window of 5 for the model.

Then, for each word in a given test puzzle, I created a vector for every context
thereof by averaging the trained embedding for each word in the individual
context (Thurnbauer et al. summed context words, though this distinction
does not affect the cosine comparison).

For the DBSCAN clustering, my parameter selection was somewhat arbitrary:
&epsilon;=.2 is close to their best result in their 'mars' example, and I
set minimum samples to 10 to keep the resulting clusters from being too numerous
(rather than their min samples of 5 for 'mars').
I fit each word's set of context vectors to a DBSCAN model&mdash;that is,
one DBSCAN for the set of one word's context vectors&mdash;and treated the
centroid of each cluster as a representation of a word's distinct sense.

Then, to identify closest-matching puzzle cards, I ran a cosine comparison
of each card's cluster centroids against all cluster centroids of other cards.

## Results

As it stands now, the results are imperfect, but may show some promise.
Consider the word set below from Connections No. 857 from 2025-10-15:

|     |       |       |       |       |
| --- | :---: | :---: | :---: | :---: |
| ___ seal               | elephant | great  | navy    | vacuum  |
| Ford models            | bronco   | fiesta | mustang | pinto   |
| NATO phonetic alphabet | bravo    | delta  | golf    | lima    |
| Types of pools         | infinity | kiddie | kidney  | olympic |
{: .no-header}
<br>

As an exploratory test, below is each word&mdash;in no particular order,
but to the exclusion of 'olympic' and 'great' simply because of the extreme
clustering time for those very common words' number of contexts&mdash;and
its three closest cluster centroids.

<div style="overflow-x: auto">
<table>
  <tbody>
    <tr><th colspan="2">fiesta</th><th colspan="2">mustang</th><th colspan="2">pinto</th><th colspan="2">bronco</th></tr>
    <tr><td>bronco</td><td>0.9103</td><td>bronco</td><td>0.9485</td><td>lima</td><td>0.9944</td><td>mustang</td><td>0.9485</td></tr>
    <tr><td>golf</td><td>0.9020</td><td>bravo</td><td>0.8688</td><td>navy</td><td>0.9188</td><td>fiesta</td><td>0.9103</td></tr>
    <tr><td>bravo</td><td>0.8757</td><td>fiesta</td><td>0.8560</td><td>elephant</td><td>0.9109</td><td>golf</td><td>0.8989</td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="2">infinity</th><th colspan="2">kiddie</th><th colspan="2">kidney</th><th colspan="2"></th></tr>
    <tr><td>bravo</td><td>0.9410</td><td>elephant</td><td>0.8395</td><td>vacuum</td><td>0.8478</td><td></td><td></td></tr>
    <tr><td>vacuum</td><td>0.9030</td><td>mustang</td><td>0.8335</td><td>elephant</td><td>0.7948</td><td></td><td></td></tr>
    <tr><td>pinto</td><td>0.8841</td><td>bronco</td><td>0.8305</td><td>infinity</td><td>0.7898</td><td></td><td></td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="2">bravo</th><th colspan="2">delta</th><th colspan="2">golf</th><th colspan="2">lima</th></tr>
    <tr><td>infinity</td><td>0.9410</td><td>elephant</td><td>0.8671</td><td>fiesta</td><td>0.9020</td><td>pinto</td><td>0.9944</td></tr>
    <tr><td>pinto</td><td>0.8906</td><td>navy</td><td>0.8549</td><td>bronco</td><td>0.8989</td><td>navy</td><td>0.9251</td></tr>
    <tr><td>fiesta</td><td>0.8757</td><td>mustang</td><td>0.8531</td><td>mustang</td><td>0.8386</td><td>elephant</td><td>0.9120</td></tr>
  </tbody>
  <tbody>
    <tr><th colspan="2">elephant</th><th colspan="2">navy</th><th colspan="2">vacuum</th><th colspan="2"></th></tr>
    <tr><td>navy</td><td>0.9697</td><td>elephant</td><td>0.9697</td><td>infinity</td><td>0.9030</td><td></td><td></td></tr>
    <tr><td>lima</td><td>0.9120</td><td>lima</td><td>0.9251</td><td>bronco</td><td>0.8938</td><td></td><td></td></tr>
    <tr><td>pinto</td><td>0.9109</td><td>pinto</td><td>0.9188</td><td>kidney</td><td>0.8478</td><td></td><td></td></tr>
  </tbody>
</table><br>
</div>

It's worth noting that this ranking does not incorporate the puzzle's
requisite 4x4 grouping (as `connector` did with its size-constrained k-means);
they are only the closest matches between the multiple
clusters/senses of each word and those of the other words.

The closest match among them, 'pinto'/'lima' at 0.9944, is consistent
with the very strong similarity between the names of beans. 
It is less clear, from this view alone, whether the similarity between
'mustang' and 'bronco' is because those are Ford models or because they
both refer to horses.

Others, at a glance, are not readily evident, such as the
found similarity between 'infinity' and 'vacuum' or 'bravo.'

## Future

Those more surprising cosine similarities may be due to the fact that the
clustering was not tuned as rigorously as Thurnbauer et al.'s
(or at all, for that matter). An obvious step toward improvement would be
to tune each clustering model to an objective metric in that same way.
In the case of very frequent words such as those excluded above, this
would require a great deal of processing time
(a single clustering of 'great', with 1.2M contexts, would take roughly
3 hours on my hardware).
This could reasonably be mitigated by taking a smaller sample of contexts
rather than every occurrence.

Assuming the clustering was appropriately tuned, the next step would be
to apply the 4x4 requirement, organizing the highest scores to some optimal
combination.

Furthermore, Thurnbauer et al. also pointed out that a TF-IDF adjustment
during the calculation of context vectors, thereby downweighting common
words among the contexts, may be effective in producing more felicitous
context vectors. This leads me to consider that class-based TF-IDF à la BERTopic
{% cite grootendorst2022 --file references %}
could be useful in identifying the senses represented by each cluster.

A potential limitation for my approach, from the beginning,
is that not all Connections puzzles' solution categories
follow a pattern of semantic similarity. While some are explicitly based
on a word's frequent context (as with the '___ seal' category), others
are not based directly on meaning or have the semantic relation obscured.
For example, the puzzle dated 2026-11-05 had 'brando,' 'gig,' 'run,' and
'whisker' as "Liquors with the last letters changed."
Basing a solution on distributional semantics,
as I've attempted, would likely struggle with these.

Even so, what I think is the most exciting course that I would like to pursue
is to explore how a neural network may be
useful in the interest of a Connections solver.
In particular, a Set Transformer
{% cite lee2019settransformerframeworkattentionbased --file references %}
would take an unordered set of vectors (all of each card's cluster centroids)
and output group labels.

## References

{% bibliography --cited --file references %}

<img class="logo-light" alt="Data provided by The New York Times" src="https://developer.nytimes.com/files/poweredby_nytimes_150b.png">
<img class="logo-dark" alt="Data provided by The New York Times" src="https://developer.nytimes.com/files/poweredby_nytimes_150c.png">
