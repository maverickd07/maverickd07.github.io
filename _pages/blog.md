---
layout: page
permalink: /blog/
title: Blog
description: Notes from my experiments with language models.
nav: true
nav_order: 1
---

<ul class="post-list">
  {% for post in site.posts %}
    {% assign minutes = post.content | strip_html | number_of_words | plus: 179 | divided_by: 180 | at_least: 1 %}
    <li>
      <h2><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      <p>{{ post.description | escape }}</p>
      <p class="post-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
        &nbsp;&middot;&nbsp; {{ minutes }} min read
      </p>
    </li>
  {% endfor %}
</ul>
