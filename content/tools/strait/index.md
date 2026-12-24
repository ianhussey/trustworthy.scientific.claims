---
title: "strait"
date: 2025-02-16
draft: false
authors: ["ian-hussey", "lukas-jung", "jamie-cummins"]
summary: "An R package that checks whether reported means and SDs are possible given the limits of the scale. Formerly called tides."
aliases: ["/tools/tides/"]
tags: ["r-package"]
categories: ["means", "standard-deviations", "sample-sizes"]
tool_type: "r-package"
implements_methods: ["grim", "grimmer"]
multi_item: "Setting provided"
source_code: "Open"
tool_url: "https://ianhussey.github.io/strait/"
language: "R"
---

When a measure has a known minimum and maximum, the reported mean limits which standard deviations are possible. strait calculates those limits and flags results that fall outside them. It also runs GRIM and GRIMMER, using scrutiny.

- [Documentation](https://ianhussey.github.io/strait/)
- [Source code](https://github.com/ianhussey/strait)
