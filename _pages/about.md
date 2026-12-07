---
permalink: /
title: "Applied & Computational Mathematics Seminar"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

The SNU Applied and Computational Mathematics seminar brings together researchers to explore how mathematical tools can be used to solve real-world problems. The talks are delivered in a casual setting by both internal and external speakers, covering a variety of subjects like computational science, machine learning, and physical science. The goal is to provide a broad overview of topics that appeal to a diverse audience. 

## Announcement

The Fall 2026 ACM seminar series has come to a successful close. <br>
We wish you all finish this semester on high note and have a meaningful winter break.

## Upcoming Seminar

{% assign today = 'now' | date: '%s' %}
{% assign upcoming_talks = site.talks2 | sort: 'date' %}
{% assign has_upcoming = false %}

{% for talk in upcoming_talks %}
{% assign talk_date = talk.date | date: '%s' %}
{% if talk_date >= today %}
<div class="notice--info">
<p><a href="{{ talk.url }}">{{ talk.title }}</a></p>
<p>Date : {{ talk.date | date: "%B %-d, %Y" }} </p><br>
</div>
{% assign has_upcoming = true %}
{% break %}
{% endif %}
{% endfor %}

---

To receive email notifications about the schedules and abstracts of the ACM seminars, you can join our mailing list [here](/mailing-list/).
