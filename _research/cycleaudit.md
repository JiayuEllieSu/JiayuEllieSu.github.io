---
layout: single
title: "CycleAudit: Directional Information Loss and Calibration in Wavelet-Augmented Time-Series Inference"
description: "I study how counting the same observations twice can make time-series estimates look more precise than they are. I derive bounds on information loss and test uncertainty estimates in simulations."
date: 2026-10-30
status: "Jiayu Ellie Su · Working paper · 2026"
classes: wide
author_profile: true
---

**Jiayu Ellie Su**  
*Working paper · 2026*

## From business cycles to wavelets

I started with a question from physics. Could I model business cycles as a driven, damped oscillator and use economic data to estimate how quickly oscillations fade, how their frequency changes, and how strongly shocks drive them?

My plan was to use wavelet coefficients as a second set of measurements because they reveal how oscillations at different time scales evolve. But I was computing those coefficients from the very same observations I had already fed into the model. What would happen to my uncertainty estimates if I treated the two as independent?

## What CycleAudit found

I derived bounds on how much information a transform can lose about different combinations of model parameters. I also constructed an example where a single correction makes the joint uncertainty region look well calibrated while the intervals for individual parameters miss in opposite directions. One is too wide and the other too narrow.

Across 16,000 simulated time series, intervals designed to contain the true parameter 95% of the time did so **94.56%** of the time on average using the full likelihood and **94.15%** using wavelets alone. When the model treated the wavelet coefficients as independent observations and gave them four times the weight, coverage fell to **62.09%**.

I returned to the original economics question by testing forecasts on historical U.S. industrial production and unemployment data. Those tests left the physical interpretation of damping and forcing unresolved.
