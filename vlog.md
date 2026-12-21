---
layout: single
title: Vlog
permalink: /vlog/
description: Posts by Jiayu Ellie Su.
classes: wide
author_profile: false
---

{% assign posts_by_date = site.vlog | where_exp: "item", "item.published != false" | sort: "date" | reverse %}
{% for entry in posts_by_date %}
<article class="creative-entry">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  <p class="creative-entry__meta">{{ entry.date | date: "%B %-d, %Y" }}</p>
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
</article>
{% else %}
<p class="creative-empty">No posts yet.</p>
{% endfor %}
