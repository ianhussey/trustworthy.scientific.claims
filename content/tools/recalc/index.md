---
title: "recalc"
summary: "An R package that recalculates p values, effect sizes and other results from reported statistics."
tool_type: "r-package"
implements_methods: ["p-values-from-test-statistics", "results-from-summary-statistics", "odds-ratios-from-counts", "whole-sample-from-subgroups"]
artifacts: ["p-values", "test-statistics", "degrees-of-freedom", "means", "standard-deviations", "sample-sizes", "effect-sizes", "counts-and-percentages", "confidence-intervals"]
authors: ["ian-hussey"]
source_code: "Open"
runs_on: "Own code"
tool_url: "https://ianhussey.github.io/recalc/"
code_url: "https://github.com/ianhussey/recalc"
last_checked: 2026-12-24
---

recalc takes into account the rounding of the reported numbers and the choices that articles often leave unstated, so it gives a range of possible results.
