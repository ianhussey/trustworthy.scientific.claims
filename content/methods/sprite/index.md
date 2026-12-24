---
title: "SPRITE"
summary: "Reconstructs data sets that could have produced a reported mean and standard deviation."
family: "reconstruction"
artifacts: ["means", "standard-deviations", "sample-sizes", "scale-ranges"]
methods_id: "sprite"
year_introduced: 2018
---

SPRITE stands for Sample Parameter Reconstruction via Iterative Techniques. It searches for sets of scores that match the reported mean, standard deviation, sample size and range. If every match looks implausible, the reported values deserve a closer look.

## Before you use it

SPRITE finds some of the possible data sets and not all of them. The limits of the scale must be known.

## Learn more

- [Full explanation in *Trustworthiness Assessment and Forensic Meta-Science*](https://trustworthyresear.ch/chapters/reconstruction_resampling_simulation_methods.html)
- [Heathers et al. (2018)](https://peerj.com/preprints/26968)

## Tools

{{< implementations >}}
