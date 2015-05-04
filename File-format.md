# Groundtruth

## Shots (.shot)

Automatic segmentation of videos into shots is provided by the task organizers.  
Participants should rely on this list of shots to return their submissions. 
They can, however, use their own segmentation algorithm internally, if needed.

A `.shot` file contains one shot per line, using the following format:

```
videoID shotNumber startTime endTime startFrame endFrame
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `startTime`: start time in seconds
- `endTime`: end time in seconds
- `startFrame`: start frame index
- `endFrame`: end frame index

#### Example

```
BFMTV_PlanetShowBiz_1981-04-17_091700 000023 00054.235 00057.890 0001354 0001440
```

## Reference (.ref)

`.ref` files provide manual annotation of the list of shots using the following file format:

```
videoID shotNumber personName
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `personName`: name of a person both visible and speaking during the shot

In case no-one is both visible and speaking during the shot, the shot simply does not appear in the file.  
In case `N > 1` people are both visible and speaking during the shot, `N` lines are added to the file (with different `personName`).

#### Example

```
BFMTV_PlanetShowBiz_1981-04-17_091700 000023 johann_poignant
```

## Evidence reference (.eviref)

`.eviref` files provides the list of shots that can serve as evidence:

```
videoID shotNumber personName evidenceSource
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `personName`: name of a person visible during the shot
- `evidenceSource`: indicates the nature of the evidence 
  * `audio` if the name of the speaker is pronounced in the [-5s, +5s] shot neighborhood
  * `image` if the name of the speaker is written on screen during the shot
  * `both` when both `audio` and `image` are true

#### Example

```
BFMTV_PlanetShowBiz_1981-04-17_091700 000023 johann_poignant audio
```


# Submission

## Labels (.label)

Label submission files should be provided by the participants using the following format:

```
videoID shotNumber personName confidence
```

- `videoID`: unique video identifier
- `shotNumber`: shot number
- `personName`: name of a person both visible and speaking during the shot
- `confidence`: confidence score (the higher, the more confident).

#### Example

```
BFMTV_PlanetShowBiz_1981-04-17_091700 000023 yohann_poignent 0.23
BFMTV_PlanetShowBiz_1981-04-17_091700 000024 yohann_poignent 0.32
BFMTV_PlanetShowBiz_1981-04-17_091700 000025 yohann_poignent 1.20
```

## Evidences (.evidence)

Evidence submission file most contain exactly one line per unique `personName` in label submission file.  
Each line points to one shot (using its `videoID`/`shotNumber` identifier) that provides evidence for `personName`. 

In case no evidence is provided, the corresponding lines in the label submission file are removed prior evaluation. 

```
personName videoID shotNumber source
```

- `personName`: name of a person
- `videoID`: unique video identifier
- `shotNumber`: shot number
- `source`: `audio` or `image`
  * `audio` if the name of the speaker is pronounced in the [-5s, +5s] shot neighborhood
  * `image` if the name of the speaker is written on screen during the shot

#### Example

```
yohann_poignent BFMTV_PlanetShowBiz_1981-04-17_091700 000024 image
```