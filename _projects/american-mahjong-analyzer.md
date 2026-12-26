---
layout: single
title: "American Mahjong Analyzer"
description: "A C++ program that ranks discards and counts the ways to complete an American Mahjong hand in one or two draws."
date: 2026-10-29
display_date: "Sep–Nov 2026"
category: project
kind: "Software project"
materials: "C++ source code, browser interface, and mathematical exposition"
primary_label: "View source code"
primary_url: "https://github.com/superposedly/mahjong-analyzer"
secondary_label: "Read exposition (PDF)"
secondary_url: "https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.pdf"
classes: wide
author_profile: true
---

{% include work-meta.html %}

I wrote **American Mahjong Analyzer** to compare possible discards. Given a list of winning patterns, the program counts how many tiles are missing from each one. It reserves natural tiles for singles and pairs before assigning jokers to larger groups.

With thirteen tiles, I can see which draws would bring me closer to a winning hand. With fourteen, I can compare discards. The two-draw option also accounts for the choice I get to make after seeing the first draw. It treats all unseen copies as equally likely and draws without replacement.

**[View the project on GitHub](https://github.com/superposedly/mahjong-analyzer)**

## Exposition

[Which Tile Should I Discard? Counting Completions in American Mahjong]({{ '/projects/mahjong-exposition/' | relative_url }})

I work through a hand where the discard that lets me win on the next draw gives me fewer ways to win over two draws.

[Read the exposition (PDF)](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.pdf) · [LaTeX source](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/Mahjong.tex) · [Example patterns](https://github.com/superposedly/mahjong-analyzer/blob/main/docs/paper/card.txt) · [C++ source code](https://github.com/superposedly/mahjong-analyzer/blob/main/hand_analyzer.hpp)
