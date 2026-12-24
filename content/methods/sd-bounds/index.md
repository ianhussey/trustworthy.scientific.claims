---
title: "SD bounds (BRIMMER)"
summary: "Checks whether a reported standard deviation is possible, given the mean, the sample size and the limits of the scale."
family: "bounds"
artifacts: ["means", "standard-deviations", "sample-sizes", "scale-ranges"]
methods_id: "sd-bounds"
year_introduced: 2026
---

On a scale with a minimum and a maximum, the mean limits how large the standard deviation can be. A reported standard deviation beyond that limit cannot be correct. BRIMMER also applies a lower limit when the data are whole numbers.

## Before you use it

The limits of the scale must be known. The upper limit applies to any data on a bounded scale, while the lower limit for whole numbers applies only to whole-number data.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/bounds_methods.html#sec-sd-bounds)
- [Hussey et al. (2026)](https://doi.org/10.31234/osf.io/4v7pe_v1)

## Tools

{{< implementations >}}
