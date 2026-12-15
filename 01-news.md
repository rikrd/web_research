---
layout: page
title: News
permalink: /news/
---

<ul class="news-list">
  {% for post in site.posts %}
    <li>
      <span class="news-date">{{ post.date | date: "%b %Y" }}</span>
      <div>
        <a class="news-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
        {% if post.description %}<p class="news-desc">{{ post.description }}</p>{% endif %}
      </div>
    </li>
  {% endfor %}
</ul>
