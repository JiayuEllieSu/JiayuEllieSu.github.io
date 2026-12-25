---
layout: single
title: "Noise-induced exclusion regions and sharp asymptotics for anchored Sobolev quadrature"
description: "We study how bounded observation errors affect numerical integration. We show why optimal sampling can skip an entire interval near a known boundary value and derive sharp bounds on how much additional samples help."
date: 2026-12-25
status: "Jiayu Ellie Su and Xiaodi Wang · Manuscript in preparation · 2026"
classes: wide
author_profile: true
---

**Jiayu Ellie Su and Xiaodi Wang**  
*Manuscript in preparation · 2026*

Suppose you know the value of a function exactly at one endpoint, but every other measurement comes with a bounded error. Where should you sample to estimate the integral as accurately as possible?

We study this question for functions whose derivatives satisfy a norm bound. Near the known endpoint, that bound can tell us more about the function than a noisy measurement would. We show that when measurements share a common positive error bound, an optimal sampling rule can leave an entire interval next to the endpoint unsampled.

We also derive the rate at which the smallest possible worst-case error approaches its noise floor as the sample count grows. For a fixed number of samples, we give a dynamic programming algorithm that finds an optimal design on a finite grid and bounds how much better a continuous design could be.
