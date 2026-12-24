---
title: "GRIM-U"
summary: "Checks whether the p value of a Mann-Whitney U test is possible, given the two sample sizes."
family: "granularity"
artifacts: ["p-values", "test-statistics", "sample-sizes"]
methods_id: "grim-u"
year_introduced: 2025
---

The Mann-Whitney test compares ranks, so with small samples its U statistic and *p* value can only take a limited set of values. GRIM-U checks whether the reported values are among them. The method is still in early development.

## Before you use it

The *p* value can be calculated in several ways, such as exactly or by approximation, and with or without corrections. All of the plausible ways need to be considered.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/granularity_methods.html#sec-grim-u)
- [Heathers and Grimes (2025)](https://medicalevidenceproject.org/grim-u-observation-establish-impossible-p-values-ranked-tests/)

## Tools

{{< implementations >}}
