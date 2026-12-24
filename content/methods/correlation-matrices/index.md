---
title: "Correlation matrices"
summary: "Checks whether a whole table of correlations is possible, taking rounding into account."
family: "bounds"
artifacts: ["correlations"]
methods_id: "correlation-matrices"
---

The correlations in a table constrain one another. If A and B are both strongly related to C, they cannot be strongly and negatively related to each other. In mathematical terms, the matrix must be positive semi-definite.

## Before you use it

The correlations must be Pearson correlations calculated from the same complete sample. Deleting missing values pair by pair, or mixing types of correlation, can produce an impossible table without any error.

## Learn more

- [port documentation](https://ianhussey.github.io/port/)

## Tools

{{< implementations >}}
