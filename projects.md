---
layout: single
title: Projects, Expositions, Talks & Lectures
permalink: /projects/
description: Independent projects, expository papers, talks, and lectures by Jiayu Ellie Su.
classes: wide
author_profile: false
---

{% assign entries = site.projects | sort: "date" | reverse %}
{% assign projects = entries | where: "category", "project" %}
{% assign expositions = projects | where: "kind", "Expository paper" %}
{% assign projects = projects | where_exp: "work", "work.kind != 'Expository paper'" %}
{% assign lectures = entries | where: "category", "lecture" %}

<nav class="work-jumps" aria-label="On this page">
  <a href="#projects">Projects ({{ projects.size }})</a>
  <a href="#expositions">Expositions ({{ expositions.size }})</a>
  <a href="#lectures">Talks &amp; Lectures ({{ lectures.size }})</a>
</nav>

## Projects

{% for entry in projects %}
{% include work-row.html entry=entry %}
{% endfor %}

## Expositions

{% for entry in expositions %}
{% include work-row.html entry=entry %}
{% endfor %}

## Talks & Lectures
{: #lectures }

{% for entry in lectures %}
{% include work-row.html entry=entry %}
{% endfor %}
