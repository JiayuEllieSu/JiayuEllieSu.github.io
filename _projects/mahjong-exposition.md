---
layout: single
title: "Which Tile Should I Discard? Counting Completions in American Mahjong"
date: 2026-12-23
description: "Why might I leave myself two tiles away from winning when I could be one tile away? I count the ways to complete a hand in two draws."
category: project
kind: "Expository paper"
materials: "6-page paper (PDF), LaTeX source, example patterns, and C++ code"
primary_label: "Read paper (PDF)"
primary_url: "https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.pdf"
secondary_label: "LaTeX source"
secondary_url: "https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.tex"
contributors_label: "Author"
contributors: "Ellie Su"
classes: wide
author_profile: true
---

{% include work-meta.html %}

Suppose I have five pairs of bamboos, a red dragon, and three winds. If I discard South, I can win by drawing North. The trouble is that three Norths have already been discarded.

I constructed eleven patterns for this example and counted the ordered pairs of draws that complete at least one of them. With two draws left, discarding East or West gives me 302 winning pairs, compared with 268 for South. What happens if I can see two jokers on the table?

I derive the counting formula and compare it with the results from my [American Mahjong Analyzer]({{ '/projects/american-mahjong-analyzer/' | relative_url }}).

**[Read the exposition (PDF)](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.pdf)**

[LaTeX source](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.tex) · [Example patterns](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/card.txt) · [C++ source code](https://github.com/superposedly/mahjong-analyzer/blob/main/hand_analyzer.hpp)
