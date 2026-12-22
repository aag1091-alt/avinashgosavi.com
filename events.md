---
layout: default
title: Judging, reviewing and community
permalink: /events/
description: Invite Avinash Gosavi to judge a hackathon or review research. See past, current and upcoming community events.
---

{%- comment -%}
An "upcoming" event counts as past at build time once its last day (end_date or
date) is more than a day behind the build clock (UTC), and the script below moves
it in the browser from the day after (visitor's local date) — so a finished event
leaves Upcoming on time even before an editor flips its status in events.yml.
{%- endcomment -%}
{%- assign ev_cutoff = site.time | date: "%s" | minus: 86400 | date: "%Y-%m-%d" -%}
{%- assign upcoming_all = site.data.events | where: "status", "upcoming" | sort: "date" -%}
{%- assign upcoming = "" | split: "" -%}{%- assign ended = "" | split: "" -%}
{%- for e in upcoming_all -%}{%- assign e_end = e.end_date | default: e.date | date: "%Y-%m-%d" -%}
{%- if e_end < ev_cutoff -%}{%- assign ended = ended | push: e -%}{%- else -%}{%- assign upcoming = upcoming | push: e -%}{%- endif -%}
{%- endfor -%}
{%- assign past = site.data.events | where: "status", "past" | concat: ended | sort: "date" | reverse -%}
<div class="events-page">
  <h1>Judging &amp; reviewing</h1>
  <p class="page-lede">I welcome invitations to judge student hackathons and review research. I work on network automation, AI systems, and developer tools. <a href="{{ site.social_links.linkedin }}">Get in touch on LinkedIn</a>.</p>
  <h2 id="current">Now</h2>
  <p id="empty-current">Available for judging and reviewer invitations.</p>
  <ul class="event-list" id="current-list"></ul>

  <h2 id="upcoming">Upcoming</h2>
  {% for role in site.data.review_roles %}
    {% unless role.closed %}<p><strong>{{ role.venue | escape }}</strong> · Artifact Evaluation Committee</p>{% endunless %}
  {% endfor %}
  {% if upcoming.size > 0 %}
  <ul class="event-list" id="upcoming-list">
    {% for e in upcoming %}{% include event-row.html e=e %}{% endfor %}
  </ul>
  <p class="events-ics" id="events-ics"><a href="{{ '/events.ics' | relative_url }}" type="text/calendar">Add upcoming events to your calendar</a> <span>(.ics — subscribe to the link and new ones appear on their own)</span></p>

  {% endif %}

  <h2 id="past">Past events</h2>
  {% for role in site.data.review_roles %}
    {% if role.closed == true %}<p><strong>{{ role.venue | escape }}</strong> · Artifact Evaluation Committee{% if role.topic %} · {{ role.topic | escape }}{% endif %}</p>{% endif %}
  {% endfor %}
  <p>I judged HackUMass XIV and mentored teams at Cal Hacks 13.0. Earlier, I helped organize meetups for Mumbai.rb in Mumbai and 757.rb in Norfolk, Virginia. While studying at Old Dominion University, I organized hackathons for other ODU students.</p>
  <ul class="event-list" id="past-list">
    {% for e in past %}{% include event-row.html e=e %}{% endfor %}
  </ul>
</div>

<script>
/* Upcoming events whose dates include today (visitor's local date) get a "Happening now" tag,
   ones still ahead get a countdown, and ones that have ended move to the top of Past (and Upcoming disappears if it empties). */
(function () {
  var d = new Date(), p = function (n) { return (n < 10 ? "0" : "") + n; };
  var today = d.getFullYear() + "-" + p(d.getMonth() + 1) + "-" + p(d.getDate());
  var up = document.getElementById("upcoming-list"), past = document.getElementById("past-list");
  if (!up) return;
  up.querySelectorAll(".event-row[data-start]").forEach(function (row) {
    if (row.dataset.end < today && past) {
      var tag = row.querySelector(".event-live");
      if (tag) tag.remove();
      past.insertBefore(row, past.firstElementChild);
    } else if (row.dataset.start <= today && today <= row.dataset.end) {
      var live = row.querySelector(".event-live");
      if (live) live.hidden = false;
      document.getElementById("current-list").appendChild(row);
      document.getElementById("empty-current").hidden = true;
    } else if (today < row.dataset.start) {
      /* Not started yet: say how far off it is ("tomorrow", "in 5 days"), by calendar days. */
      var s = row.dataset.start.split("-");
      var days = Math.round((new Date(+s[0], s[1] - 1, +s[2]) - new Date(d.getFullYear(), d.getMonth(), d.getDate())) / 864e5);
      var name = row.querySelector(".event-name");
      if (name && days > 0) {
        var c = document.createElement("span");
        c.className = "event-countdown";
        c.textContent = days === 1 ? "tomorrow" : "in " + days + " days";
        name.parentNode.insertBefore(c, name.nextSibling);
      }
    }
  });
  if (!up.children.length) {
    up.hidden = true;

    var ics = document.getElementById("events-ics");
    if (ics) ics.hidden = true;
  }
})();
</script>
