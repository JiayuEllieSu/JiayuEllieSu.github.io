---
layout: single
title: Music
permalink: /music/
description: Compositions and musical background by Jiayu Ellie Su.
classes: wide
author_profile: false
---

## Selected Compositions
{: #compositions }

I share some of my music here, including pieces I’m still working on. I save others for separate projects.

<div class="creative-entry" id="string-quartet-in-f-major">
  <h3>String Quartet in F Major</h3>
  <p class="creative-entry__meta">String quartet · In progress</p>
</div>

<div class="creative-entry" id="rainy-night">
  <h3>Rainy Night</h3>
  <p class="creative-entry__meta">Piano · In progress</p>
</div>

{% assign music_items = site.music | sort: "date" | reverse %}
{% assign compositions = music_items | where: "category", "composition" %}
{% assign scores = music_items | where: "category", "sheet-music" %}
{% assign recording = site.static_files | where: "path", "/assets/reflections.mp3" | first %}
{% assign score = site.static_files | where: "path", "/assets/reflections.pdf" | first %}
<div class="creative-entry" id="reflections">
  <h3>Reflections</h3>
  <p class="creative-entry__meta">Piano · July 2026</p>
  {% if recording %}
  <audio controls preload="metadata" src="{{ recording.path | relative_url }}"></audio>
  {% endif %}
  <p>{% if score %}<a href="{{ score.path | relative_url }}">Score (PDF)</a> · {% endif %}{% if recording %}<a href="{{ recording.path | relative_url }}">Recording (MP3)</a>{% else %}Recording forthcoming{% endif %}</p>
</div>

{% assign recording = site.static_files | where: "path", "/assets/waltzing-about.mp3" | first %}
{% assign score = site.static_files | where: "path", "/assets/waltz-in-a-major.pdf" | first %}
<div class="creative-entry" id="waltz-in-a-major">
  <h3 id="waltzing-about">Waltzing About</h3>
  <p class="creative-entry__meta">Piano · April 2026</p>
  {% if recording %}
  <audio controls preload="metadata" src="{{ recording.path | relative_url }}"></audio>
  {% endif %}
  <p>{% if score %}<a href="{{ score.path | relative_url }}">Score (PDF)</a> · {% endif %}{% if recording %}<a href="{{ recording.path | relative_url }}">Recording (MP3)</a>{% else %}Recording forthcoming{% endif %}</p>
</div>

{% assign recording = site.static_files | where: "path", "/assets/momentum.mp3" | first %}
{% assign score = site.static_files | where: "path", "/assets/momentum.pdf" | first %}
<div class="creative-entry" id="momentum">
  <h3>Momentum</h3>
  <p class="creative-entry__meta">Piano · December 2025</p>
  <p>I was playing around with composing in different modes when I wrote this piece.</p>
  {% if recording %}
  <audio controls preload="metadata" src="{{ recording.path | relative_url }}"></audio>
  {% endif %}
  <p>{% if score %}<a href="{{ score.path | relative_url }}">Score (PDF)</a> · {% endif %}{% if recording %}<a href="{{ recording.path | relative_url }}">Recording (MP3)</a>{% else %}Recording forthcoming{% endif %}</p>
</div>

{% for entry in compositions %}
<div class="creative-entry">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  {% if entry.date %}<p class="creative-entry__meta">{% if entry.title == "String Quartet in D Major" %}String quartet · {% endif %}{{ entry.date | date: "%B %Y" }}</p>{% endif %}
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
  {% if entry.title == "String Quartet in D Major" %}
  <audio controls preload="metadata" >
    <source src="{{ '/String%20Quartet%20in%20D%20major%20by%20Jiayu%20Ellie%20Su.mp3' | relative_url }}" type="audio/mpeg">
    Your browser does not support audio playback.
  </audio>
  <p><a href="{{ '/String%20Quartet%20in%20D%20major%20by%20Jiayu%20Ellie%20Su.mp3' | relative_url }}">Recording (MP3)</a></p>
  {% endif %}
</div>
{% endfor %}

<div class="creative-entry" id="chello-in-f">
  <h3>Chello in F</h3>
  <p class="creative-entry__meta">Two cellos and piano · April 2025</p>
  <p>This was my first official composition.</p>
  <audio controls preload="metadata" src="{{ '/assets/chello-in-f.mp3' | relative_url }}"></audio>
  <p><a href="{{ '/assets/chello-in-f.mp3' | relative_url }}">Recording (MP3)</a></p>
</div>

{% if scores.size > 0 %}
## Sheet Music
{% for entry in scores %}
<div class="creative-entry">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  {% if entry.date %}<p class="creative-entry__meta">{{ entry.date | date: "%B %Y" }}</p>{% endif %}
  {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
</div>
{% endfor %}
{% endif %}

## Musical background

Music has been a part of my life for as long as I can remember. I began learning piano at five and violin at six, before switching from violin to cello at eleven. Along the way, I also had chances to learn the recorder, clarinet, and ukulele at school.

For years, most of my musical experience centered on performing. I completed Level 9 piano performance with the Royal Conservatory of Music, won awards at piano competitions, and performed at Carnegie Hall several times. On cello, I have played in school, youth, and chamber orchestras, including as a section leader and soloist. I was selected for the Western Connecticut Middle School Regional Music Festival in both 2023 and 2024, ranking fourth among the selected cellists from more than 30 middle schools. I also played in a community cello ensemble, where performing alongside other cellists deepened my appreciation for harmony, blending, and the different roles a single instrument can take within a group. Together, these experiences gave me different ways of thinking about melody, harmony, and what each instrument contributes to an ensemble.

I became increasingly interested in writing music of my own. In ninth grade, I took a composition class at school that went beyond the AP Music Theory curriculum, which gave me the chance to explore more advanced ideas in harmony and composition. After years of learning and performing music written by other people, I found it especially exciting to start putting my own musical ideas together. Composition now feels like a way to bring together what I've learned from piano, violin, cello, and music theory.
