---
layout: single
title: Projects & Lectures
permalink: /projects/
description: Independent projects, expository papers, and lectures by Jiayu Ellie Su.
classes: wide
author_profile: false
---

{% assign entries = site.projects | sort: "date" | reverse %}
{% assign projects = entries | where: "category", "project" %}
{% assign lectures = entries | where: "category", "lecture" %}

<nav class="work-jumps" aria-label="On this page">
  <a href="#projects">Projects ({{ projects.size }})</a>
  <a href="#lectures">Lectures ({{ lectures.size }})</a>
</nav>

## Projects

{% for entry in projects %}
{% include work-row.html entry=entry %}
{% endfor %}

## Lectures

{% for entry in lectures %}
{% include work-row.html entry=entry %}
{% endfor %}
