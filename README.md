# Errata to the Open Scriptures Hebrew Bible

Corrections to the lemmas, the morphology codes and the division of words into parts in the
[Open Scriptures Hebrew Bible](https://github.com/openscriptures/morphhb) (OSHB, the repository `morphhb`).

The morphology of OSHB is the main grammatical analysis at
[Studia Hebraica Digitalia](https://hebraica-digitalia.org). It covers more than 300,000 words, and we are grateful to
its makers for the work and for giving it to everyone. This is the full list of the corrections with which we use it,
for the OSHB project and for anyone else who works with its data: 286 values in 255 words.

## The tables

Tab-separated text, UTF-8, no quoting; the first line names the columns. One row is one word.

| File | Words | What it holds |
|---|---|---|
| `1_errors.tsv` | 222 | OSHB contradicts its own text, its own lemma or code, or its usage elsewhere |
| `2_readings_and_conventions.tsv` | 33 | **not errors**: we chose another possible reading, or one way of coding where OSHB has several |

### Columns

- `ref`: the verse, as in OSHB's `osisID` (`1Kgs.6.17`).
- `word_id`: the `id` of the word in OSHB's files (`<w id="...">`), the surest way to find it.
- `reading`: `ketiv` or `qere`; empty for an ordinary word.
- `word`, `lemma`, `morph`: what OSHB has. `/` separates the parts of a word.
- `word_corrected`, `lemma_corrected`, `morph_corrected`: the value after the correction; **empty means unchanged**. In
  `word_corrected` only the place of `/` changes, never a letter or a point.
- `kind`: what sort of correction it is.
- `reason`: why, in a sentence or two.

### Kinds

| Kind | Table 1 | Table 2 |
|---|---|---|
| parts of a compound name | 54 | 25 |
| lemma on a pronominal suffix | 48 | |
| letter of the lemma missing (`7451` for `7451 a`) | 22 | |
| pronoun and suffix confused (`Pp`, `Sp`, `Sn`) | 21 | |
| lemma of a neighbouring word, or its code | 16 | |
| division of the word | 14 | |
| lemma | 12 | 1 |
| code of a prefix | 12 | |
| morphology code | 10 | |
| article in a preposition (`R`, `Rd`) | 7 | 7 |
| lemma of the undivided word | 6 | |

Some rows of table 1 are repeated many times and are perhaps a habit of coding rather than a slip: the preposition's
lemma repeated on the suffix (`m/4480 a` in all 38 places with the suffix 2mp), and Ramoth-gilead, whose parts are
nowhere joined with `+`. We list them as errors because OSHB codes the like otherwise elsewhere. On a few parts of
compound names the code `Np` is a rule of ours; the reason says so.

## Which version of OSHB

We work with the files of the directory `wlc/` as they were on the branch `master` at commit
[`3d15126`](https://github.com/openscriptures/morphhb/commit/3d15126fb1ef74867fc1434be1942e837932691f). On 27 December
2026 every value in the columns `word`, `lemma` and `morph` was compared with `master` at commit
[`db6c5c9`](https://github.com/openscriptures/morphhb/commit/db6c5c9b46b8f39346f10915ddb1a70dcd429901): all of them
still stand there.

## How it was done

The places were found by programs: words whose text, lemma and code do not agree in their parts; the same form coded in
different ways; places where OSHB and the [BHSA](https://github.com/ETCBC/bhsa) of the ETCBC divide or analyse a word
differently; verb forms that do not fit their paradigm. An AI model (Claude, by Anthropic) helped to write the programs
and to assess the places and proposed corrections, and it wrote the reasons given here. The corrections were decided by
the editor of Studia Hebraica Digitalia, regular ones as groups.

## What was not checked

**OSHB was not proofread from beginning to end.** An analysis that is wrong but consistent with itself was not looked
for, and where OSHB and the BHSA differ legitimately we left OSHB as it is, but for a few rows of table 2. So the list is neither complete nor
free of mistakes. Corrections are welcome: please open an issue.

## Licence

The tables: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Studia Hebraica Digitalia,
https://hebraica-digitalia.org.

They quote the lemmas and the morphology codes of OSHB, which are under the same licence: original work of the Open
Scriptures Hebrew Bible available at https://github.com/openscriptures/morphhb. The text of the Westminster Leningrad
Codex is in the public domain.
