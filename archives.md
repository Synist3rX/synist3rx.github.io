---
layout: page
permalink: /Archives
title: Archives
description: Lista de todas las publicaciones del Blog.
page_id: 0
---

<section>
  {% if site.posts[0] %}
    {% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
    {% assign site_time = site.time | date: '%s' | plus: 0 %}
    {% for year in posts_by_year %}
      <div id="{{ year.name }}"></div>
      <h3 class="archives-head">
        <a href="#{{ year.name }}">
          {{ year.name }}
        </a>
      </h3>
      {% assign posts_by_month = year.items | group_by_exp: "post", "post.date | date: '%B'" %}
      {% for month in posts_by_month %}
        <div id="{{ year.name }}-{{ month.name | slugize }}"></div>
        <h4 class="archives-head">
          <a href="#{{ year.name }}-{{ month.name | slugize }}">
            {{ month.name }}
          </a>
        </h4>
        <ul>
          {% for post in month.items %}
            {% assign post_date = post.date | date: '%s' | plus: 0 %}
            {% if site_time >= post_date or site.debug == true %}
              <li class="archives-link-mark">
                <time>{{ post.date | date:"%d %b" }} - </time>
                <small class="post-meta">#{{ post.page_id }}</small>
                <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}" class="archives-link-capsule">
                  {{ post.title }}
                </a>
              </li>
            {% endif %}
          {% endfor %}
        </ul>
      {% endfor %}
    {% endfor %}
  {% endif %}
</section>
