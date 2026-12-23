---
layout: single
title: "HistoRange: Histology-Guided Modeling of Anisotropic Diffusion and Effective Signaling Range in Spatial Transcriptomics"
description: "A computational framework using histology-derived anisotropic transport to study spatial ligand-receptor signaling and assess effective signaling-range identifiability."
date: 2026-10-29
status: "Manuscript submitted to PLOS Computational Biology · JMM 2027 poster"
classes: wide
author_profile: true
---

**HistoRange** is a computational research project studying how tissue architecture influences cell-cell signaling in spatial transcriptomics. It uses registered hematoxylin-and-eosin (H&E) histology to construct a spatially varying, direction-dependent transport model, then analyzes associations between predicted ligand exposure and receptor responses.

The central question is whether the **geometry of tissue** can help explain not just where signaling interactions are associated with a response, but also the spatial scale over which secreted signals appear to act.

## Mathematical and computational approach

The framework separates **interaction detection** from **effective-range estimation** so that it does not automatically assign a meaningful physical range to every fitted interaction.

1. **Histology and geometry:** extract tissue structure and local orientations from H&E images, defining an anisotropic transport tensor while respecting tissue boundaries and holes.
2. **Transport modeling:** propagate ligand source fields through a screened diffusion equation with no-flux boundary conditions, using finite-element numerical methods.
3. **Spatial association testing:** evaluate whether predicted exposure is associated with receptor response using covariance-aware generalized least squares and bootstrap-based inference.
4. **Effective-range identifiability:** assess whether supported secreted interactions permit a finite transport-length estimate, and report uncertainty or nonidentifiability when the data do not resolve a range.
5. **Robustness and specificity:** evaluate the contribution of matched histology and the stability of inferred ranges separately from the primary detection results.

One model component takes the form

<p style="text-align:center">−∇ · (<i>A</i>(<i>x</i>) ∇<i>u</i>(<i>x</i>)) + ℓ<sup>−2</sup><i>u</i>(<i>x</i>) = <i>q</i>(<i>x</i>).</p>

where *A(x)* is the spatially varying anisotropic transport tensor, *q(x)* is the ligand source field, and ℓ is the candidate signaling-length scale.

## Why this interested me

Biological tissue is not a homogeneous medium. Cells, fibers, boundaries, and morphological structures can make communication depend on **direction as well as distance**. HistoRange brings together partial differential equations, numerical linear algebra, spatial statistics, and computational biology to investigate that relationship.

The implementation includes Python modules for histology processing, mesh construction, finite-element transport, spatial inference, range estimation, and synthetic validation experiments.

**[Explore the HistoRange code and documentation on GitHub](https://github.com/JiayuEllieSu/HistoRange)**

## JMM 2027 poster

I’ll present HistoRange at the 2027 Joint Mathematics Meetings in Chicago on Thursday, January 14, from 3:30 to 5:00 p.m. CST. My poster is **number 382** in the JMM Exhibit Hall, part of the AMS-PME Undergraduate Student Poster Session II.

[Read the poster abstract in the JMM program](https://meetings.ams.org/math/jmm2027/meetingapp.cgi/Paper/72738).
