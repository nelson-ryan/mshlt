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
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=808">
Missed Connection: Everybody, everywhere.
<br>
I think I have spring fever.
</a>
</div>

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

<div class="callout callout-info" markdown="0">
{% include icon.html name="quote" class="callout-icon" %}
<a style="font-weight:400" href="https://asofterworld.com/index.php?id=838">
Crowds make me lonely.
<br>
Until I start trying to guess which one of them
<br>
is feeling the same way.
</a>
</div>


# <a href="{{ site.links.github }}/{{ page.title }}">{% include icon.html name="github" %} <code>{{ page.title }}</code></a><br><small><small>Looking for Connections in All the Wrong Places</small></small>

The concept for this project began in a very basic form as part of
LING 508 (Computational Techniques for Linguists), later becoming a bit more
developed as a project for LING 582 (Advanced Statistical NLP).

## Goal and Background

At its heart, the core goal of the project is to create an automated solver
for the New York Times Games Connections puzzle.

Connections is a daily puzzle that presents the user with 16
items—generally individual words or short phrases—on 16 "cards" that the user is
challenged to group into four categories of four cards according to unspecified
commonalities within each category.
Most commonly, said commonalities are semantic, often specifically words that
appear within some given context.

The words presented are ofen deliberately chosen for their ambiguity,
providing misdirection as part of the challenge.
Even so, there is always only one possible solution.

For example, in the puzzle dated 2025-10-15,
'PINTO' and 'LIMA' may refer types of beans, whereas the
correct groupings are Ford models and NATO phonetic letters.
Similarly, 'GOLF' is a model of car, but the only possible solution to
the whole puzzle requires it be grouped with 'LIMA'.

<img class="logo-light" src="{{ '/images/nyt_lite.png' | relative_url }}">
<img class="logo-dark"  src="{{ '/images/nyt_dark.png' | relative_url }}">


### <code style="color: var(--text-primary)">connector</code>

[{% include icon.html name="github" %}
The original form of the project]({{ site.links.github }}/connector)
was fairly simplistic. The relevant components were:

 * Retrieval of puzzle information for a given date directly from NYT Games' API
 * Retrieval of [Stanford GloVe embeddings](https://nlp.stanford.edu/projects/glove)
 stored in a local MySQL database
 * k-means grouping on cosine similarities of the word vectors

This version had a number of shortcomings.
Perhaps the most notable, which `convector` aimed to resolve, was that
the GloVe embeddings combined all senses of any given word. That is,
because the vector of 'MUSTANG' combined both the car and the horse, that vector
would not be as close to the vector of 'PINTO' as if both vectors only
represented the cars. I concluded, then, that a necessary prerequisite to
solving the puzzle would be to felicitously represent not only the words
themselves, but each distinct possible meaning of the words.

Thus the goal of `convector` became to:

1. Disambiguate the words on the puzzle cards
1. Group the words according to the nearest *possible* meanings between them

### Thurnbauer et al.

Meanwhile, {% nocite thurnbauer2023 --file references %}
[Thurnbauer et al. (2023)](#mcq2008)
present a method of unsupervised
word-disambiguation by means of density-based clustering (DBSCAN) based on
a given target word's context in a corpus.

## Approach

I chose, then, to adapt a somewhat simplified approach to word-disambiguation
to the task of the Connections solver.
That is, to roughly recreate the word-disambiguation process and use the
resulting vectors to find the nearest words within any given Connections puzzle.

While I was able to obtain the code used by Thurnbauer et al. for their
published paper, I found that it relied heavily on a pre-existing model,
i.e. that which they trained for their own use, and various external files.
Indeed, I had no expectation to use their particular model (not only because
it used the German wikipedia), this left me to devise the preprocessing
and training.

I largely followed what Thurnbauer et al. described in their paper.
That is, I also used Wikipedia as a corpus (albeit the English one).
Similarly, I followed their lead in using Spacy for preprocessing and CBOW
with a window of 5 for the model.

Then, for each word in a given test puzzle, a vector for every context therof
was created by averaging the trained embedding for each word in the individual
context.

The set of context vectors were then fit to a DBSCAN model—that is, one DBSCAN
for the set of one word's context vectors. Roughly following Thurnbauer et al.,
the parameters used for DBSCAN were an epsilon value of .2 and a minimum count
of 10.
The DBSCAN result is then a set of clustered vectors, meant to correspond to
a distinct or polysemic sense of a word.

As a first pass of comparing these clusters, I chose to represent the cluster
with the centroid of its members, then ran a cosine comparison of each of a
word's clusters against all clusters of other words.

## Results and Errors

As it stands now, the results are imperfect, but may show some promise.
consider the word set below from Connections No. 857 from 2025-10-15:

|     |       |       |       |       |
| --- | :---: | :---: | :---: | :---: |
| Types of pools         | infinity | kiddie | kidney  | olympic |
| NATO phonetic alphabet | bravo    | delta  | golf    | lima    |
| Ford models            | bronco   | fiesta | mustang | pinto   |
| ___ seal               | elephant | great  | navy    | vacuum  |
{: .no-header}
<br>

As an exploratory test, below are each word—in no particular order,
but to the exclusion of 'olympic' and 'general'—and the top closest (in terms of
cosine similarity) cluster centroid vector.

While the result does not conform to the puzzle categories
(which is not to be expected, because the types of *intuitive* similarity are
not the same in each group), there are identifiable commonalities within
a group's rankings.

These commonalities also indicate some of the possible red herrings of the
puzzle.
For example, there is a pattern of models of cars being grouped together;
while this is an intended categorization, the inclusion of 'golf' (a Volkswagen
model) is reasonable. Similarly, 'lima' and 'pinto' are near, being names of
beans.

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

Of course, this is just a start.
There are a few ways in which these can be refined.
Here, I've only compared cluster centroids, whereas Thurnbauer et al.
offer different types of comparisons that yield different similarities:
thematic similarity versus similarity in type and function.

Given that the different categorizations from the puzzle use different types of
similarity, multiple such means of comparison should be incorporated.

Even then, I will need to devise a way to perform the grouping that best allows
for an even classification of four words into four groups. This is a matter
of future consideration.

## Other future improvements

It is worth acknowledging that there is already a follow-up paper from (many of)
the same authors:
{% cite reisinger2024 --file references %};
however, I have not yet delved into this later work.

{% cite lee2019settransformerframeworkattentionbased --file references %};

It is also worth acknowledging that Thurnbauer et al. themselves pointed out
that a TF-IDF adjustment on context words may be effective in narrowing words'
distinct meanings; I believe that that is a reasonable assessment.

That being said, mine is still very much an incomplete project, so there is
much to be done in order to apply these clustered vectors to the puzzle.

One thing that stands out in particular if I were to continue with the
DBSCAN approach is that
considerations must be made for the computational time required by DBSCAN,
which is impractical for common words, appearing to run at O(n^2).
For instance, 'navy', with 349,335 occurrences, took a bit over 18 minutes.
Meanwhile, extrapolating for 'great', with 1.2 million occurrences,
could take as much as 3 hours (to say nothing of memory limitations).
For the moment, I've simply excluded from testing any words with excessive
counts. It consider it might be reasonable to simply set a cap on the number
of occurrences/contexts to use, randomly sampled, which I imagine would still
be plenty of data to capture the distinct clusters.

## [Link to code repo](https://github.com/uazhlt-ms-program/ling-582-fall-2025-course-project-code-1184776211)

## Reproducibility

See [README](https://github.com/uazhlt-ms-program/ling-582-fall-2025-course-project-code-1184776211)

## References

{% bibliography --cited --file references %}

<img class="logo-light" src="https://developer.nytimes.com/files/poweredby_nytimes_150b.png">
<img class="logo-dark"  src="https://developer.nytimes.com/files/poweredby_nytimes_150c.png">
