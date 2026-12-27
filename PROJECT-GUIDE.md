# Project guide: openintro.biomedical

`openintro.biomedical` is a learnr2 tutorial package with one tutorial
per chapter of *Introductory Statistics for the Life and Biomedical
Sciences* (1st edition, 2020) by Julie Vu and David Harrington, covering
biostatistical study design, diagnostic probability, discrete and
continuous distributions, parametric and simulation-based inference,
simple and multiple linear regression with confounding adjustment, and
categorical epidemiology (relative risk, odds ratios, and Fisher’s exact
test) in R.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

This file is the package’s `PROJECT-GUIDE.md`, which the guide requires
of every collection (§1, *The project guide*). It says only what is
specific to this package: its source, what the guide leaves to the
project, and the departures. `CLAUDE.md` only imports it. Both are
build-ignored.

## The source

**[*Introductory Statistics for the Life and Biomedical
Sciences*](https://www.openintro.org/book/biostat/)** (1st edition,
2020) by Julie Vu and David Harrington. Its LaTeX source is
[dave-harrington/oi_biostat_text](https://github.com/dave-harrington/oi_biostat_text),
with 8 numbered chapters (appendices on exercise solutions and
probability tables are omitted).

**License: [CC BY-SA
3.0](https://creativecommons.org/licenses/by-sa/3.0/)**, as stated in
`extraTeX/preamble/copyright_derivative_oi_biostat.tex` (*“Copyright ©
2020. First Edition… available under a Creative Commons
Attribution-ShareAlike 3.0 Unported United States license”*). The
guide’s *copy and adapt* rules apply (§7, *The source’s license*):
acknowledge in the last paragraph of each tutorial’s Summary with:
`Many sentences in this tutorial come from the chapter, used under the book's [CC BY-SA 3.0 license](https://creativecommons.org/licenses/by-sa/3.0/).`

Each chapter’s tutorial:

| \# | Directory | Chapter | Source directory |
|----|----|----|----|
| 1 | `introduction-to-data` | [Introduction to Data](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_intro_to_data_oi_biostat) | `ch_intro_to_data_oi_biostat` |
| 2 | `probability` | [Probability](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_probability_oi_biostat) | `ch_probability_oi_biostat` |
| 3 | `distributions` | [Distributions of Random Variables](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_distributions_oi_biostat) | `ch_distributions_oi_biostat` |
| 4 | `foundations-for-inference` | [Foundations for Inference](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_inference_foundations_oi_biostat) | `ch_inference_foundations_oi_biostat` |
| 5 | `inference-for-means` | [Inference for Numerical Data](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_inference_for_means_oi_biostat) | `ch_inference_for_means_oi_biostat` |
| 6 | `simple-linear-regression` | [Simple Linear Regression](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_simple_linear_regression_oi_biostat) | `ch_simple_linear_regression_oi_biostat` |
| 7 | `multiple-regression` | [Multiple Linear Regression](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_multiple_linear_regression_oi_biostat) | `ch_multiple_linear_regression_oi_biostat` |
| 8 | `inference-for-proportions` | [Inference for Categorical Data](https://github.com/dave-harrington/oi_biostat_text/tree/master/ch_inference_for_props_oi_biostat) | `ch_inference_for_props_oi_biostat` |

## What this package sets

- **Reference tutorial:** `inst/tutorials/introduction-to-data/`. Copy
  its patterns.
- **Data** comes from CRAN
  **[openintro](https://openintrostat.github.io/openintro/)**, which
  ships the book’s clinical and biomedical datasets (`LEAP`, `famuss`,
  `nhanes.samp`, `nhanes.samp.adult`, `nhanes.samp.adult.500`,
  `dds.discr`, `frog`, `arenosa`, `cdc.samp`, `yrbss`, `thermometry`,
  `swim`, `prevend`, `prevend.samp`, `forest.birds`, `sugar.levels.A`,
  `sugar.levels.B`, `hyperuricemia`), avoiding any non-CRAN `Remotes`
  dependency on `oibiostat`.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset>`); Chapters 3
  to 8 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None.
