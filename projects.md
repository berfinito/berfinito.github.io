---
layout: default
title: Work
description: "Machine learning and NLP projects by Berfin Celik."
permalink: /projects/
---

<header class="page-header">
  <h1>Work</h1>
</header>

{% include project-list.html heading="h2" long=true %}

<h2 class="earlier-heading">Earlier work</h2>
<ul class="earlier">
  {% for project in site.data.earlier_work %}
    <li><strong>{{ project.title }}</strong> <span>{{ project.description }}</span> {% if project.github %}<a href="{{ project.github }}" target="_blank" rel="noopener">Code</a>{% endif %}</li>
  {% endfor %}
</ul>
