---
layout: default
title: Projects
description: "ML, NLP, and backend projects by Berfin Celik: LLM fine-tuning, ASR pipelines, deepfake detection, and more."
permalink: /projects/
---

<div class="page-header">
  <span class="page-label">Work</span>
  <h1>Projects</h1>
  <p style="color:var(--text-muted);margin-top:.5rem;font-size:1rem;">
    Things I've built.
  </p>
</div>

<div class="card-grid">
  {% assign featured_projects = site.projects | where: "featured", true | sort: "order" %}
  {% for project in featured_projects %}
    <div class="card">

      {% if project.label %}
        <span class="card-lang">{{ project.label }}</span>
      {% endif %}

      <h3><a href="{{ project.github }}" target="_blank" rel="noopener">{{ project.title }}</a></h3>

      {% if project.description %}
        <p class="card-desc">{{ project.description }}</p>
      {% endif %}

      <div class="card-footer">
        <a href="{{ project.github }}" target="_blank" rel="noopener" class="card-link">Code ↗</a>
        {% if project.report %}
          <a href="{{ project.report }}" class="card-demo" download>Report ↓</a>
        {% endif %}
        {% if project.demo %}
          <a href="{{ project.demo }}" target="_blank" rel="noopener" class="card-demo">Demo ↗</a>
        {% endif %}
      </div>

    </div>
  {% endfor %}
</div>

<div class="earlier-work">
  <h2 class="earlier-work-heading">Earlier work</h2>
  <ul class="earlier-list">
    {% assign earlier_projects = site.projects | where: "featured", false | sort: "order" %}
    {% for project in earlier_projects %}
      <li class="earlier-item">
        <div class="earlier-meta">
          {% if project.label %}
            <span class="earlier-label">{{ project.label | upcase }}</span>
          {% endif %}
          <a href="{{ project.github }}" target="_blank" rel="noopener" class="card-link earlier-code">Code ↗</a>
        </div>
        <div class="earlier-title">
          <a href="{{ project.github }}" target="_blank" rel="noopener">{{ project.title }}</a>
        </div>
        {% if project.description %}
          <p class="earlier-desc">{{ project.description }}</p>
        {% endif %}
      </li>
    {% endfor %}
  </ul>
</div>
