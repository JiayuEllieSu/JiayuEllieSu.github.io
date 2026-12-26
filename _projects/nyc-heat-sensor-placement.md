---
layout: single
title: "Where Should New York City Put One More Heat Sensor?"
date: 2025-06-01
display_date: June 2025
description: "I used R to compare two ways to place a heat sensor in New York City. Should it fill the largest gap on the map or go where temperature estimates were least reliable?"
category: project
kind: "Data science project in R"
setting: "Stanford Pre-Collegiate Summer Institutes"
primary_label: "View R code"
primary_url: "https://github.com/superposedly/nyc-heat-sensor-placement"
secondary_label: "Results"
secondary_url: "https://github.com/superposedly/nyc-heat-sensor-placement/tree/main/results"
classes: wide
author_profile: false
---

{% include work-meta.html %}

For my Introduction to Data Science project, I asked where one more sensor would help New York City detect days when street temperatures reached 90°F.

Using summer 2018 data, I picked two locations. The largest gap in the network was in the Bronx. The spot where the network had the most trouble estimating temperatures on hot days was in East New York, Brooklyn.

I tested each placement using summer 2019 observations at 93 other locations. I counted a miss whenever the temperature at a location reached 90°F but the network estimated it would stay below that threshold. A false alarm was the reverse.

| Sensor placement | Misses | False alarms |
|:---|---:|---:|
| No additional sensor | 378 | 420 |
| Bronx | 441 | 355 |
| East New York | 323 | 695 |

Compared with the original network, adding the East New York sensor caught 55 more hot days across the 93 locations, at the cost of 275 more false alarms. The Bronx sensor cut false alarms by 65 but missed 63 more hot days.

[View the R code and data on GitHub](https://github.com/superposedly/nyc-heat-sensor-placement) · [See the results at different thresholds](https://github.com/superposedly/nyc-heat-sensor-placement/blob/main/results/event_metrics.csv)
