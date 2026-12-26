---
layout: single
title: "Rellich"
description: "A compiler in early development for turning wave equations into simulations and checking how accurately they reproduce the motion."
date: 2026-12-26
display_date: "Dec 2026–present"
category: project
kind: "Software project"
materials: "Project overview on GitHub"
primary_label: "View on GitHub"
primary_url: "https://github.com/superposedly/Rellich"
classes: wide
author_profile: true
---

{% include work-meta.html %}

A simulated pendulum can conserve energy perfectly and still swing at the wrong frequency. How would you catch that if all you checked was energy?

I’m designing **Rellich** to turn equations of motion into C++ simulations and check the results against the original equations. I’m starting with a mass between two springs, where I can work out the motion by hand and see exactly how much the simulation falls behind.

Eventually, I’d like to use Rellich to study waves in networks of acoustic resonators. When a wave seems to stay near its starting point, how much of that apparent trapping could come from the numerical method?

[View Rellich on GitHub](https://github.com/superposedly/Rellich)
