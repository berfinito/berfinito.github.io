---
layout: default
title: Home
---

<section class="hero">
  <h1>Berfin Celik</h1>

  <p>ML and backend engineer in Leeds. I spent two years writing .NET services that ran in production — first a real-time system routing items along warehouse conveyor lines, then a school platform I helped build end to end — before taking an MSc in Computer Science and AI at Bradford, where I built an NLP pipeline for three low-resource languages and graduated with a Distinction.</p>

  <p>I am looking for ML or backend engineering roles in the UK, and I have full right to work here until November 2027.</p>

  <div class="hero-actions">
    <a href="{{ '/projects/' | relative_url }}" class="btn btn-primary">View projects</a>
    <a href="{{ '/assets/cv.pdf?v=2026-12-31' | relative_url }}" class="btn" download>Download CV</a>
  </div>

  <p class="contact-line">
    <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a> ·
    <a href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener">GitHub</a> ·
    <a href="https://linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noopener">LinkedIn</a>
  </p>
</section>

<p class="previously">Previously at Path Product, Argevi Software &amp; Automation, and Turkuvaz Media Group. MSc from the University of Bradford.</p>

<section class="home-section">
  {% assign home_projects = site.projects | where: "home", true | sort: "order" %}
  {% for project in home_projects %}
    <div class="feature">
      <h2><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h2>
      <p>{{ project.summary }}</p>
      {% if project.image %}
        <a href="{{ project.url | relative_url }}"><img src="{{ project.image | relative_url }}" alt="{{ project.image_alt }}" /></a>
        {% if project.image_caption %}<p class="caption">{{ project.image_caption }}</p>{% endif %}
      {% endif %}
    </div>
  {% endfor %}
  <p><a href="{{ '/projects/' | relative_url }}">View all projects &rarr;</a></p>
</section>

<p class="home-section">The quickest way to reach me is email: <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>.</p>
