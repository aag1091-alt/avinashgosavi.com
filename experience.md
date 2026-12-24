---
layout: default
description: "Avinash Gosavi on building cloud networking at Cisco Meraki, job search at Handshake and apartment search at ForRent and CoStar."
title: Experience
permalink: /experience/
---

<div class="experience-page">
  <h1>Experience</h1>
  <p class="experience-lede">I started writing Ruby in Mumbai in 2011. Since then, I’ve worked on how people find apartments, apply for jobs, and manage networks. Today I’m a Staff Software Engineer at Cisco Meraki.</p>

  <div class="timeline">
    {% for job in site.data.experience %}
    <section class="timeline-item">
      <header class="timeline-header">
        <h2 class="timeline-company" id="{{ job.company | replace: '&', ' and ' | slugify }}">{{ job.company }}</h2>
        {% if job.roles.size > 1 %}<span class="timeline-span">{{ job.span }}</span>{% endif %}
      </header>
      <p class="timeline-location">{{ job.location }}</p>
      {% for role in job.roles %}
      {%- capture role_key %}{{ job.company }} {{ role.title }}{% endcapture %}
      <div class="timeline-role" id="role-{{ role_key | replace: '&', ' and ' | slugify }}">
        <div class="timeline-heading">
          <h3 class="timeline-role-title">{{ role.title | escape }}</h3>
          <span class="timeline-period">{{ role.period }}</span>
        </div>
        {% for highlight in role.highlights %}
        <p>{{ highlight | escape }}</p>
        {% endfor %}
      </div>
      {% endfor %}
      {% if job.tags %}
      <p class="timeline-tags">{{ job.tags | join: " · " | escape }}</p>
      {% endif %}
    </section>
    {% endfor %}
  </div>
</div>
