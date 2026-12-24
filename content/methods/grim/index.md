---
title: "GRIM"
summary: "Checks whether a reported mean is possible, given the sample size and whole-number data."
family: "granularity"
artifacts: ["means", "sample-sizes"]
methods_id: "grim"
year_introduced: 2016
---

GRIM stands for Granularity-Related Inconsistency of Means. The mean of whole-number scores can only take certain values for a given sample size. For example, 20 people answering one Likert item cannot have a mean of 1.47, because their total score would have to be 29.4.

## Before you use it

The data must be whole numbers. When a score is the average of several items, the number of items must be taken into account, or correct means can be flagged as impossible. With large samples every mean is possible, so the test cannot find anything.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/granularity_methods.html#sec-grim)
- [Brown and Heathers (2017)](https://doi.org/10.1177/1948550616673876)

## Tools

{{< implementations >}}
