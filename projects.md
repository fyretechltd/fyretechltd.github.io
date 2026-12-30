---
layout: default
title: Projects
permalink: /projects/
---

# Projects

## What we build

- **iPhone and iPad apps.** Simple, private tools that work offline.
- **Android apps.** The same care, for Android phones and tablets.
- **Mac and Windows software.** Pay once, no subscription.
- **Games.** Calm, polished games with realistic physics.
- **Web apps.** Quick tools that run in your browser and keep your data on your device.

## Current projects

{% if site.data.projects and site.data.projects.size > 0 %}
<ul class="projects">
{% for project in site.data.projects %}
  <li class="card">
    {% if project.image %}<img class="card-image" src="{{ project.image }}" alt="{{ project.image_alt }}"{% if project.image_width %} width="{{ project.image_width }}" height="{{ project.image_height }}"{% endif %}>{% endif %}
    <div class="card-body">
      <div class="card-title">
        {% if project.icon %}<img src="{{ project.icon }}" alt="" width="56" height="56">{% endif %}
        <div>
          <h3>{{ project.name }}</h3>
          <p>{{ project.description }}</p>
        </div>
      </div>
      {% if project.details %}
      <ul>
        {% for item in project.details %}<li>{{ item }}</li>{% endfor %}
      </ul>
      {% endif %}
      {% if project.platforms or project.status %}<p class="card-meta">{{ project.platforms }}{% if project.platforms and project.status %} · {% endif %}{{ project.status }}</p>{% endif %}
      <p><a href="{{ project.url }}">View {{ project.name }} →</a></p>
    </div>
  </li>
{% endfor %}
</ul>
{% else %}
Our first projects are in development. They will be listed here as they launch.
{% endif %}
