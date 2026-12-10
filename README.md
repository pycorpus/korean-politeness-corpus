# Korean Politeness Corpus

[![DOI](https://zenodo.org/badge/github/1490750715.svg)](https://doi.org/10.5281/zenodo.25032136)

## Overview

The Korean Politeness Corpus contains 10,515 posts from Korean local-government civil-complaint boards (민원 게시판), each rated for politeness by human annotators. Every post was rated by five annotators (six for 200 posts) on an integer scale from −5 to +5. Each post also carries a normalized score and a three-way label: polite, neutral, or non-polite.

- Creators: Yongjoon Cho and Hee-Don Ahn, 2026
- Content: full title and body of each post
- Period: 2004-01-23 to 2024-08-26 (most posts are from 2018 onward)
- Size: 10,515 posts, about 1.87 million characters of body text
- Sources: five municipal boards, coded B1 to B5 in each document ID (for example, B2-2289): B1 (3,489 posts), B2 (2,570), B3 (1,798), B4 (1,763), B5 (895). The municipalities are not named.

## Data collection

- Posts were collected from public civil-complaint boards run by local governments, where anyone can read the posts.
- Only posts that make a request were collected, and only posts of about five sentences or fewer.
- Each collector covered different regions.

## Text normalization

The posts as published by the municipalities had already been de-identified and proofread by contractors working for them. We then edited the text lightly, as follows.

- Spelling errors and typos were corrected with a Korean spell checker. Spellings the writer clearly used on purpose were kept.
- Missing punctuation, especially sentence-final periods, was added. A title that ends in a finite verb form also gets a period.
- Words that made a sentence hard to understand in context were corrected or deleted.
- Lines broken in the middle of a sentence were joined. A blank line in the original was treated as a paragraph break.

The texts are therefore not verbatim records of what the posters wrote.

## De-identification

Personal information about the posters was de-identified by the municipalities before the posts were made public. In addition, we de-identified the names of institutions and places and other proper names in two ways.

- Replacement or deletion: a proper name was replaced with a general word (for example, a named festival became "festival") or deleted when the sentence stayed clear without it. Specific years and dates were replaced with general expressions such as "this year" or with an arbitrary date.
- Masking: a proper name that could not be replaced was masked with an angle-bracket tag for its type, such as `<place>` or `<person>`. URLs were masked as `<url>`, and identifying numbers as `<number>`.

The original text is not included in this release.

There are 47 tag types. The most frequent are:

`<city>` 3,826, `<place>` 2,685, `<dong>` 1,915, `<apartment>` 1,725, `<park>` 949, `<street>` 822, `<district>` 631, `<county>` 630, `<station>` 619, `<address>` 519, `<number>` 473, `<stream>` 403, `<elementary_school>` 398, `<myeon>` 387, `<mountain>` 377, `<market>` 337, `<person>` 318, `<bridge>` 292, `<eup>` 284, `<company>` 275, `<ri>` 227, `<province>` 166, `<middle_school>` 162, `<university>` 149, `<hospital>` 141, `<river>` 137, `<high_school>` 130, `<url>` 70.

`<dong>`, `<eup>`, `<myeon>` and `<ri>` are Korean administrative units.

## Annotation

All scores and labels were assigned by human annotators. No automatically generated or AI-generated labels are included.

### Task

Annotators read the title and body of each post and imagined themselves as the civil servant in charge of it. They judged how polite or impolite the post was, first choosing a category and then a score within it.

| Category | Score |
| --- | --- |
| rude | −5, −4 |
| non-polite | −3, −2, −1 |
| neutral | 0 |
| polite | +1, +2, +3 |
| over-polite | +4, +5 |

### Definition of politeness given to annotators

- Politeness is the degree to which the way a message is expressed respects the addressee's face and shows courtesy and civility.
- Politeness is independent of the content of the request. It concerns how the request is conveyed, not what is requested.
- Annotators were told not to apply fixed scoring rules. For example, adding one point for a greeting such as 안녕하세요 or subtracting one point for its absence was not allowed.
- **polite**: the civil servant in charge would feel the post is polite and courteous.
- **neutral**: the post focuses on its content and is neither polite nor impolite; the civil servant would feel neither pleased nor offended.
- **non-polite**: the expression is discourteous or impolite enough that the civil servant could feel offended.
- **rude** and **over-polite**: impoliteness or politeness is excessive.

### Annotators

- Each post was rated by a team of five annotators (six for 200 posts). Team members were replaced over the course of the project, so 16 annotators took part in total. They are labelled R01 to R16 in this release. R01 and R02 rated every post; the others each rated part of the posts.
- Annotator background: 14 undergraduate students and 2 graduate students (one master's student and one doctoral student).

### Scores and labels

- `normalized_score` is the mean of per-annotator z-scores. Each annotator's ratings are standardized by that annotator's mean and population standard deviation over all posts they rated, and the standardized ratings of a post are averaged. It can be recomputed exactly from `annotations`.
- `binary` was assigned separately from the scores. When collecting the posts, five undergraduate students labelled each post polite, neutral or non-polite, aiming at a ratio of about 30% polite, 40% neutral and 30% non-polite. Two graduate students then cross-checked the labels. Because `binary` comes from a different procedure, it does not always agree with `normalized_score`.

Label distribution: polite 3,188, neutral 4,137, non-polite 3,190.

Inter-annotator agreement on the −5 to +5 scores is moderate: Krippendorff's α = 0.55 (interval). Disagreement between annotators is kept in the data, since every individual rating is released.

## Files

### `korean_politeness_corpus.json`

```json
{
  "metadata": {"title": "korean-politeness-corpus", "creator": ["Yongjoon Cho", "Hee-Don Ahn"], "year": "2026", "...": "..."},
  "documents": [
    {
      "id": "B2-2289",
      "date": "2004-01-23",
      "title": "눈길 제설하길 바람!",
      "content": ["어이 눈길 제설 좀 해 주지 으잉?"],
      "normalized_score": -2.173785,
      "binary": "non-polite",
      "annotations": {"R03": -2, "R04": -1, "R14": -3, "R01": -3, "R02": -3}
    }
  ]
}
```

`content` is a list of paragraphs.

### `korean_politeness_corpus.csv`

One row per post. The columns are `id, date, title, content, normalized_score, binary, R01 … R16`. A cell is empty when that annotator did not rate the post. Paragraphs in `content` are joined with line breaks. The file is UTF-8 with a BOM, so it opens directly in Excel.

### Other files

- `LICENSE`: license notice
- `CITATION.cff`: citation metadata, which GitHub shows as "Cite this repository"

## Version history

- **1.0.1** (2026-12-10): Fixed a duplicate document ID. Two different posts were both labelled `B1-0595`; the post dated 2019-10-14 (title "보건소") is now `B1-0596`. No text or ratings were changed.
- **1.0** (2026-12-10): First public release.

## License

This dataset is released under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, provided you give appropriate credit.

## Citation

If you use this dataset, please cite it as follows.

Cho, Yongjoon, and Hee-Don Ahn. 2026. Korean Politeness Corpus (Version 1.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25032136

```bibtex
@dataset{cho_ahn_2026_kpc,
  author    = {Cho, Yongjoon and Ahn, Hee-Don},
  title     = {Korean Politeness Corpus},
  year      = {2026},
  version   = {1.0.1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25032136}
}
```
