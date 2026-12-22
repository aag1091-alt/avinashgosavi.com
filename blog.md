---
layout: default
description: "Writing by Avinash Gosavi on distributed systems, API design, privacy-first AI tools, agent memory and the craft of software engineering."
title: All Posts
---


<div class="journal">
  <h1>Writing</h1>
  <p class="journal-links"><a href="/paper-tldr/">Paper summaries</a> · <a href="/feed.xml">RSS</a></p>
  {% comment %}Keep old topic bookmarks working without a filter toolbar.{% endcomment %}
  {% for tag in site.tags %}{% assign first_post = tag[1] | first %}<a class="legacy-topic" id="{{ tag[0] | slugify }}" href="{{ first_post.url }}">Latest in {{ tag[0] | escape }} →</a>{% endfor %}
  {% include writing-list.html count=site.posts.size %}
</div>
