---
title: Research
layout: page
permalink: /research/
---
UNDER CONSTRUCTION

{% comment %} Project cards, hidden until the project pages are published (see _config.yml).
<ul class="research-grid">
  {% for project in site.projects %}
  <li>
    <a class="research-card" href="{{ project.url | relative_url }}">
      {% if project.thumbnail %}
      <img class="research-card-image" src="{{ project.thumbnail | relative_url }}" alt="{{ project.thumbnail_alt | escape }}" width="368" height="368" loading="lazy">
      {% endif %}
      <div class="research-card-content">
        <h2>{{ project.title | escape }}</h2>
        <p class="research-card-author">{{ project.author | escape }}</p>
        <p>{{ project.summary | escape }}</p>
        <span class="research-card-link">Read overview</span>
      </div>
    </a>
  </li>
  {% endfor %}
</ul>
{% endcomment %}
