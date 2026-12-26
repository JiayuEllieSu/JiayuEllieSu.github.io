---
layout: single
title: Dimensional
description: "I’m building a tool that uses the Buckingham Pi theorem to find simple combinations of physical quantities whose units cancel out."
category: project
kind: Software project
date: 2026-12-19
display_date: "Dec 2026–present"
primary_label: View on GitHub
primary_url: https://github.com/superposedly/dimensional
classes: wide
author_profile: false
---

{% include work-meta.html %}

{{ page.description }}

For example, if you know a fluid’s density ρ, flow speed U, characteristic length L, and dynamic viscosity μ, you can combine them into the Reynolds number, ρUL/μ. It has no units and tells you how inertia compares with viscosity in the flow.

The same variables can give you many equivalent answers. The reciprocal of the Reynolds number works just as well mathematically. I’m exploring how to use linear algebra and integer optimization to pick out combinations that are easy to interpret.

[View on GitHub]({{ page.primary_url }})
