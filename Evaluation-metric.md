The official metric for the "Person Discovery" task is the EwMAP (Evidence-weighted Mean Average Precision).

### Hypotheses

Participants are asked to provide two hypotheses files per run: a [`.label`](File-format#labels-label) and an [`.evidence`](File-format#evidences-evidence) file.

#### Labels

The `.label` file provides, for each shot, the list of [`personName`](Person-name) who are both visible and audible.
The `.label` file format is described in the [File format](File-format#labels-label) section.

#### Evidences

The `.evidence` file provides the evidence for each unique [`personName`](Person-name) in the `.label` file.
The `.evidence` file format is described in the [File format](File-format#evidences-evidence) section:  

`personName videoID shotNumber source`

A shot is an evidence for a given [`personName`](Person-name) if and only if:
- the face of [`personName`](Person-name) face is visible during the shot,
- the name of [`personName`](Person-name) is
   * either written on screen during the shot
   * or pronounced during the shot and its [-5s, +5s] neighborhood.

### Evaluation of evidences

For each query q (e.g. `nicolas_sarkozy`), the evidence with the higher [Levenshtein ratio](https://rawgit.com/ztane/python-Levenshtein/master/docs/Levenshtein.html#Levenshtein-ratio) r between `evidencePersonName` and `queryPersonName` is chosen to be the evidence for query `q`.

The correctness `C(q)` of the evidence is then computed as follows:
  - if groundtruth says that this is actually an evidence for `queryPersonName`, then `C(q) = r` if r > 0.95 and `C(q) = 0` otherwise.
  - if groundtruth says that this is not an evidence, then `C(q) = 0`.

### Evaluation of labels

For each query q (e.g. `nicolas_sarkozy`), shots for which `personName == evidencePersonName` are selected and ranked according to their `confidence` score -- allowing to compute `AP(q)` average precision. 

Mean Average Precision (MAP) is then computed as the mean of `AP(q)` over all queries q:  
[[images/MAP.png]]

### Evidence-weighted Mean Average Precision (EwMAP)

In real-world conditions, evidences should help a human annotator double-check the automatically-generated index, even for people they did not know beforehand.

Therefore, mean Average Precision is modified slightly to take the correctness of evidences into account:  
[[images/EwMAP.png]]