---
layout: single
title: Writing
permalink: /writing/
description: Poetry, essays, creative prose, and reflections by Jiayu Ellie Su.
classes: wide
author_profile: false
---

I share a selection of my writing here, including pieces I may still revise. I save others for separate projects.

{% assign writing_items = site.writing | sort: "date" | reverse %}
{% assign poetry = writing_items | where: "category", "poetry" %}
{% assign essays = writing_items | where: "category", "essay" %}
{% assign reflections = writing_items | where: "category", "reflection" %}
{% assign creative_prose = writing_items | where: "category", "creative-prose" %}

{% assign books = writing_items | where: "category", "book" %}

## Selected Book Manuscripts
{: #book-manuscript }

{% for entry in books %}
<article class="creative-entry creative-entry--book">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  <p class="creative-entry__meta">{{ entry.subtitle | escape }} · Revised manuscript, November 2026</p>
  <p>{{ entry.description | escape }}</p>
  <p><a href="{{ entry.manuscript_pdf | relative_url }}">Read the manuscript (PDF, 84 pages)</a></p>
</article>
{% endfor %}

<article class="creative-entry creative-entry--book" id="what-becomes-of-yesterday">
  <h3>What Becomes of Yesterday</h3>
  <p class="creative-entry__meta">Book in progress</p>
  <p>How much of an ordinary day could I reconstruct a year later? In essays and poems, I follow the physical traces of a single day, from the warmth of an empty chair to the fading sound of a piano note.</p>
</article>

## Ongoing Projects
{: #ongoing-projects }

<article class="creative-entry">
  <h3><a href="https://github.com/superposedly/the-shoulders-of-giants/blob/main/README.md">The Shoulders of Giants</a></h3>
  <p>An open-source collection celebrating the lives, ideas, and discoveries of mathematicians, physicists, and scientists throughout history.</p>
</article>

## Selected Poetry
{: #poetry }
{% if poetry.size > 0 %}
{% for entry in poetry %}
<div class="creative-entry verse-index">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  {% if entry.display_date %}<p class="creative-entry__meta">{{ entry.display_date | escape }}</p>{% elsif entry.date %}<p class="creative-entry__meta">{{ entry.date | date: "%B %Y" }}</p>{% endif %}
</div>
{% endfor %}
{% else %}
<p class="creative-empty">Poems will appear here.</p>
{% endif %}

{% if essays.size > 0 %}
## Selected Essays
{: #essays }
{% for entry in essays %}
<div class="creative-entry">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  {% if entry.date %}<p class="creative-entry__meta">{{ entry.date | date: "%B %Y" }}</p>{% endif %}
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
</div>
{% endfor %}
{% endif %}

{% if creative_prose.size > 0 %}
## Selected Creative Prose
{: #creative-prose }
{% for entry in creative_prose %}
<div class="creative-entry">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  {% if entry.date %}<p class="creative-entry__meta">{{ entry.date | date: "%B %Y" }}</p>{% endif %}
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
</div>
{% endfor %}
{% endif %}

