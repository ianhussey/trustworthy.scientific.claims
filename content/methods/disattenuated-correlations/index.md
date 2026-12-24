---
title: "Disattenuated correlations"
summary: "Checks whether a correlation is possible, given the reliability of the two measures."
family: "bounds"
artifacts: ["correlations", "reliabilities"]
methods_id: "disattenuated-correlations"
---

Measurement error weakens correlations. Dividing a correlation by the square root of the product of the two reliabilities estimates the correlation without that error. If the result is above 1, the reported numbers do not fit together.

## Before you use it

The reliabilities should come from the same sample as the correlation. Sampling error can also produce values above 1.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/bounds_methods.html#sec-disattenuation)
- [Spearman (1904)](https://doi.org/10.2307/1412159)

## Tools

{{< implementations >}}
