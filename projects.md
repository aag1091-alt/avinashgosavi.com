---
layout: default
description: "Open-source side projects by Avinash Gosavi — NetConfig SLM, network automation, encrypted memory for AI agents, voice AI, local-first tools and developer utilities."
title: Projects
permalink: /projects/
---

<div class="projects-page">
  <h1>Projects</h1>
  <p class="projects-lede">I build tools for network automation, private AI memory, and voice apps. My <a href="/research/">research notes</a> cover the experiments behind them.</p>
  <p>Two questions guide my research. How can a network agent <a href="/post/netconfig-recovery-verification/">prove a fix worked</a>? And how can an AI assistant <a href="https://doi.org/10.5281/zenodo.19154079">remember private information</a> while you keep control of it?</p>
  {% assign order = "Network automation|Memory & privacy for AI|Agents & voice|Tools I wanted for myself|Just for fun" | split: "|" %}
  {% for cat in order %}
  {% assign group = site.data.projects | where: "category", cat %}
  {% if group.size > 0 %}
  {% assign cat_slug = cat | slugify %}
  <h2 class="project-category" id="{{ cat | replace: '&', ' and ' | slugify }}" data-cat="{{ cat_slug }}"><span class="project-category-icon" aria-hidden="true">{% include project-icon.html cat=cat_slug %}</span>{{ cat }}</h2>
  <div class="project-grid">
    {% for project in group %}
      {% include project-card.html project=project %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}
</div>
