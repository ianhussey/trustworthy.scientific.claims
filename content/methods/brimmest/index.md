---
title: "BRIMMEST"
summary: "Checks whether a mean and standard deviation could come from any set of whole-number scores on the scale."
family: "combined"
artifacts: ["means", "standard-deviations", "sample-sizes", "scale-ranges"]
methods_id: "brimmest"
year_introduced: 2026
---

BRIMMEST combines the granularity and bounds checks in one exact test. It works out every combination of rounded mean and standard deviation that whole-number scores on the scale can produce, and checks whether the reported pair is one of them.

## Before you use it

The data must be whole numbers, and the limits of the scale must be known.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/combined_granularity_and_bounds_methods.html#sec-combined)
- [Hussey et al. (2026)](https://doi.org/10.31234/osf.io/4v7pe_v1)

## Tools

{{< implementations >}}
