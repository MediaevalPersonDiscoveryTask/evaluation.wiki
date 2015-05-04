## Official evaluation metric

### Hypotheses

Participants are asked to provide two hypotheses files per run: a [`.label`](File-format#labels-label) and an [`.evidence`](File-format#evidences-evidence) file.

#### Labels

The `.label` file provides, for each shot, the list of `personName` who are both visible and audible.  
The `.label` file format is described in the [File format](File-format#labels-label) section.

#### Evidences

The `.evidence` file provides the evidence for each unique `personName` in the `.label` file.  
The `.evidence` file format is described in the [File format](File-format#evidences-evidence) section:  
`evidencePersonName videoID shotNumber source`

A shot is an evidence for a given `personName` if and only if:
- the face of `personName` face is visible during the shot,
- the name of `personName` is
   * either written on screen during the shot
   * or pronounced during the shot and its [-5s, +5s] neighborhood.

### Evaluation of evidences

For each query q (e.g. `nicolas_sarkozy`), the evidence with the higher [Levenshtein ratio](https://rawgit.com/ztane/python-Levenshtein/master/docs/Levenshtein.html#Levenshtein-ratio) r between `evidencePersonName` and `queryPersonName` is chosen to be the evidence for query `q`:




If the shot defined by the corresponding pair `videoID` / `shotNumber` is 

If 

The correctness `C(q)` of this evidence is
 0 if r < 0.95 and r otherwise.  
The overall quality of evidences can be computed as the mean of `C(q)` over all queries q.

### Evaluation of labels: Mean Average Precision

Based on the `.label` file, we will build and select a set of queries Q following the `personName` convention (e.g. `nicolas_sarkozy`, `barack_obama`).

For each query q (e.g. `nicolas_sarkozy`), the shots for which an hypothesized `personName` is close enough to the query q (based on a normalized Levenshtein distance) are selected and ranked according to their `confidence` score -- allowing to compute `AP(q)` average precision. 

Mean Average Precision (MAP) is computed as the mean of `AP(q)` over all queries q.

### Joint evaluation: Evidence-weighted Mean Average Precision (EwMAP)

In real-world conditions, evidences should help a human annotator double-check the automatically-generated index, even for people they did not know beforehand. Therefore, provided 

Average precision will be modified slightly to take the quality of evidences into account. Hence, instead of a binary judgment (relevant vs. not relevant), shot relevance will be computed as follows (the value of α will be discussed during the development phase):

Correct labels with incorrect evidences would, indeed be use





## Alternative evaluation metrics

### Mean Average Precision (MAP)