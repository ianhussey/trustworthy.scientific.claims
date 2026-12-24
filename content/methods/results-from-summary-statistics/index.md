---
title: "Tests and effect sizes from summary statistics"
summary: "Recalculates p values and effect sizes from reported means, standard deviations and sample sizes."
family: "recalculation"
artifacts: ["means", "standard-deviations", "sample-sizes", "p-values", "effect-sizes"]
methods_id: "results-from-summary-statistics"
---

Each group's mean, standard deviation and sample size are enough to recalculate a *t* test and a standardised effect size such as Cohen's *d*. These can be compared with the values that the article reports.

## Before you use it

The reported numbers are rounded, and articles often leave out details such as whether Welch's test was used. The recalculated result is therefore a range and not a single number.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/recalculation_methods.html#sec-recalc-smd-escalc)
- [Brown (2018)](https://steamtraen.blogspot.com/2018/01/some-quick-and-dirty-r-code-for.html)

## Tools

{{< implementations >}}
