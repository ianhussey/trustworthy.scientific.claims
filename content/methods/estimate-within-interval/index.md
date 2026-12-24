---
title: "Estimate within its confidence interval"
summary: "Checks whether an estimate lies inside its confidence interval, and where it lies within it."
family: "bounds"
artifacts: ["effect-sizes", "confidence-intervals"]
methods_id: "estimate-within-interval"
---

An estimate outside its own confidence interval almost always means that one of the three numbers is wrong. For many methods the estimate should also be in the middle of the interval, on the log scale for ratios.

## Before you use it

Some methods give intervals that are not symmetric, so an estimate that is off-centre is weaker evidence of an error than one that is outside the interval.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/bounds_methods.html#sec-estimates-in-cis)
- [Georgescu and Wren (2018)](https://doi.org/10.1093/bioinformatics/btx811)

## Tools

{{< implementations >}}
