
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Introductory Statistics for the Life and Biomedical Sciences Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/openintro.biomedical/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/openintro.biomedical/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/openintro.biomedical/>

## About this package

**openintro.biomedical** is a collection of tutorials, one per chapter,
accompanying [*Introductory Statistics for the Life and Biomedical
Sciences*](https://www.openintro.org/book/biostat/) (1st edition, 2020)
by Julie Vu and David Harrington. Students work through each chapter’s
biostatistical ideas in R, using AI to build an analysis in their own
Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**: each tutorial is a
Quarto document rendered to a static web page.

## Installation

Install the development version from [GitHub](https://github.com/) with:

``` r
remotes::install_github("learnr2-tutorials/openintro.biomedical", dependencies = TRUE)
```

This also installs **learnr2** from CRAN and every package the tutorials
use, including **openintro** (which ships the book’s clinical and
biomedical datasets). Rendering a tutorial requires the [Quarto
CLI](https://quarto.org/docs/get-started/).

## Suggested paths

- **Full biostatistics sequence:** Tutorials 1 through 8 in order,
  moving from clinical trials and observational cohorts (`LEAP`,
  `famuss`, `dds.discr`) through diagnostic screening probability and
  distributions to *t*-inference, ANOVA, confounding-adjusted regression
  (`prevend.samp`), and categorical epidemiology.
- **Clinical inference & epidemiology focus:** Tutorials 1, 2, 4, 5, and
  8 for courses centered on diagnostic testing, clinical trial
  endpoints, relative risk, and case-control odds ratios.
- **Biomedical regression modeling:** Tutorials 1, 6, and 7 for courses
  emphasizing continuous biomarker modeling, confounding adjustment,
  interaction terms, and model selection.

No tutorial relies on one-time setup done in another, so a course can
start anywhere on its path.

## Tutorials

The recommended way to launch tutorials is with the [R Tutorials
extension for VS
Code](https://open-vsx.org/extension/PPBDS/vscode-r-tutorials), which
lists every installed tutorial and lets you start one with a click.

As a backup, you can launch a tutorial from the R console with
`learnr2::run_tutorial()`, providing the short name of the tutorial and
the package name.

    learnr2::run_tutorial(name = "introduction-to-data",
                         package = "openintro.biomedical")

- *Introduction to Data* (“introduction-to-data”). Chapter 1: study
  design, clinical trials (`LEAP`), biomedical data matrices (`famuss`,
  `nhanes.samp.adult.500`), numerical and categorical summaries, and
  confounding (`dds.discr`).
- *Probability* (“probability”). Chapter 2: disjoint and independent
  events, conditional probability, Bayes’ theorem for diagnostic
  screening (sensitivity, specificity, PPV, and NPV), and Mendelian
  genetics.
- *Distributions of Random Variables* (“distributions”). Chapter 3:
  discrete and continuous random variables, binomial, normal, Poisson,
  geometric, negative binomial, and hypergeometric distributions in
  clinical and laboratory settings.
- *Foundations for Inference* (“foundations-for-inference”). Chapter 4:
  sampling variability, the Central Limit Theorem, confidence intervals,
  hypothesis testing, decision errors, and statistical power with
  `yrbss`, `cdc.samp`, and `nhanes.samp.adult`.
- *Inference for Numerical Data* (“inference-for-means”). Chapter 5:
  one-sample, paired, and two-sample *t*-tests, sample-size and power
  calculations, one-way ANOVA, and Bonferroni multiple comparisons with
  `thermometry`, `swim`, `famuss`, and `dds.discr`.
- *Simple Linear Regression* (“simple-linear-regression”). Chapter 6:
  scatterplots, least-squares lines, residual diagnostics, R-squared,
  slope inference, and confidence versus prediction intervals with
  `prevend.samp` and `nhanes.samp.adult.500`.
- *Multiple Linear Regression* (“multiple-regression”). Chapter 7:
  confounding adjustment (`prevend.samp` statin cognitive study and
  `dds.discr`), adjusted R-squared, multi-level predictors, interaction
  terms, and model selection (`nhanes.samp.adult.500`, `forest.birds`).
- *Inference for Categorical Data* (“inference-for-proportions”).
  Chapter 8: one- and two-proportion inference, chi-square and Fisher’s
  exact tests in contingency tables (`LEAP`, `famuss`), relative risk,
  and odds ratios in case-control studies.
