---
layout: single
title: Blog
permalink: /blog/
description: Notes on math, physics, and things I’m working on.
classes: wide
author_profile: false
---

<p>Notes on math, physics, and things I’m working on. <a href="{{ site.substack_url }}">Subscribe on Substack</a></p>

{% assign posts_by_date = site.blog | where_exp: "item", "item.published != false" | sort: "date" | reverse %}
{% for entry in posts_by_date %}
<article class="creative-entry">
  <h2><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h2>
  <p class="creative-entry__meta"><time datetime="{{ entry.date | date: '%Y-%m-%d' }}">{{ entry.date | date: "%B %-d, %Y" }}</time></p>
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
</article>
{% else %}
<p class="creative-empty">No posts yet.</p>
{% endfor %}
