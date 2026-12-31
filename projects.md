---
layout: default
title: Work
description: "Machine learning and NLP projects by Berfin Celik."
permalink: /projects/
---

<header class="page-header">
  <h1>Work</h1>
</header>

<ul class="rows">
  {% assign featured_projects = site.projects | where: "featured", true | sort: "order" %}
  {% for project in featured_projects %}
    <li>
      <h2><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h2>
      <p>{{ project.summary }}</p>
    </li>
  {% endfor %}
</ul>
