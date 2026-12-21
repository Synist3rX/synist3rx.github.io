---
layout: page
permalink: /Archives
title: Archives
description: Lista de todas las publicaciones del Blog.
page_id: 0
---

{% include search-filter.html
  input_id="archive-search-input"
  clear_id="archive-search-clear"
  status_id="archive-search-status"
  placeholder="Título1, Título2, 2026, diciembre, 16, #10,21,26-31"
  entry_selector=".archive-entry"
  group_selector=".archive-month,.archive-year"
  wrapper_class="search-page-search"
  result_singular="publicación encontrada"
  result_plural="publicaciones encontradas"
%}

<section class="archive-results">
  {% if site.posts[0] %}
    {% assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
    {% assign site_time = site.time | date: '%s' | plus: 0 %}
    {% for year in posts_by_year %}
      <div class="archive-year" data-year="{{ year.name }}">
        <div id="{{ year.name }}"></div>
        <h3 class="archives-head">
          <a href="#{{ year.name }}">
            {{ year.name }}
          </a>
        </h3>
        {% assign posts_by_month = year.items | group_by_exp: "post", "post.date | date: '%B'" %}
        {% for month in posts_by_month %}
          <div class="archive-month" data-month="{{ month.name | slugize }}">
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
                  <li
                    class="archives-link-mark archive-entry"
                    data-search="{{ post.title | downcase }} {{ post.date | date: '%Y %m %d %Y-%m-%d %B %b' | downcase }} post {{ post.page_id }}"
                    data-year="{{ post.date | date: '%Y' }}"
                    data-month="{{ post.date | date: '%m' }}"
                    data-day="{{ post.date | date: '%d' }}"
                    data-page-id="{{ post.page_id }}"
                  >
                    <time>{{ post.date | date:"%d %b" }} - </time>
                    <small class="post-meta">#{{ post.page_id }}</small>
                    <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}" class="archives-link-capsule">
                      {{ post.title }}
                    </a>
                  </li>
                {% endif %}
              {% endfor %}
            </ul>
          </div>
        {% endfor %}
      </div>
    {% endfor %}
  {% endif %}
</section>
