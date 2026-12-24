---
title: "p values from test statistics"
summary: "Recalculates a p value from the reported test statistic and degrees of freedom."
family: "recalculation"
artifacts: ["p-values", "test-statistics", "degrees-of-freedom"]
methods_id: "p-values-from-test-statistics"
year_introduced: 2016
---

A test statistic and its degrees of freedom determine the *p* value, so the *p* value can be recalculated and compared with the reported one. This is the method used by statcheck, which finds the results in an article automatically.

## Before you use it

One-sided tests and corrected *p* values can look like errors. Automatic extraction from a PDF can also misread a result, so check each one against the article.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/recalculation_methods.html#sec-statcheck)
- [Nuijten et al. (2016)](https://doi.org/10.3758/s13428-015-0664-2)

## Tools

{{< implementations >}}
