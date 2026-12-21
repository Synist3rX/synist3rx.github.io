---
layout: page
permalink: /Collections
title: CyberVault
description: Lista de Colecciones.
page_id: 0
vault_groups:
  - title: "RedVault"
    collections:
      - title: "Especialización en Linux para Red Team"
        ids: [26, 27, 28, 29, 30, 31]
      - title: "OverTheWire Writeups"
        ids: [32]
  - title: "LinuxPath"
    collections:
      - title: "Linux desde cero"
        ids: [8, 9, 10, 11, 12, 13]
      - title: "Fundamentos de Shell"
        ids: [1, 2]
  - title: "DevStack"
    collections:
      - title: "APIs y Desarrollo Web"
        ids: [15, 16, 17]
      - title: "Datos, JSON y Tokens"
        ids: [14, 24, 25]
      - title: "Arquitectura y Buenas Prácticas"
        ids: [23]
  - title: "OpenSource"
    collections:
      - title: "Fundamentos de Software Libre"
        ids: [3, 4, 5, 6, 7]
  - title: "InfoBase"
    collections:
      - title: "Conceptos esenciales de Informática"
        ids: [18, 19, 20, 21, 22]
---

{% include search-filter.html
  input_id="collections-search-input"
  clear_id="collections-search-clear"
  status_id="collections-search-status"
  placeholder="Colección1, Colección2, 2026, diciembre, 16, #10,21,26-31"
  entry_selector=".search-entry"
  group_selector=".search-group"
  index_selector=".search-index-entry"
  wrapper_class="search-page-search"
  result_singular="resultado encontrado"
  result_plural="resultados encontrados"
%}

<div class="search-page-content">
<p class="tabs-textcolor">Colecciones:</p>
<ul class="collection-index">
  {% for group in page.vault_groups %}
    <li class="categories-link-mark search-index-entry" data-index-key="{{ group.title | slugize }}">
      <a href="#{{ group.title }}" class="categories-link-capsule">
        {{ group.title }}
      </a>
      <ul>
        {% for collection in group.collections %}
          <li class="categories-link-mark search-index-entry" data-index-key="{{ collection.title | slugize }}">
            <a href="#{{ collection.title }}" class="categories-link-capsule">
              {{ collection.title }}
            </a>
          </li>
        {% endfor %}
      </ul>
    </li>
  {% endfor %}
</ul>

<div><br><hr><br></div>
</div>

{% assign site_time = site.time | date: '%s' | plus: 0 %}
{% for group in page.vault_groups %}
  <div class="category-group search-group">
    <div id="{{ group.title }}"><br></div>
    <h2 class="category-head">
      <a href="#{{ group.title }}" class="categories-link-capsule categories-link-capsule-title">
        {{ group.title }}
      </a>
    </h2>
    {% for collection in group.collections %}
      <div class="search-group">
        <div id="{{ collection.title }}"><br></div>
        <h3 class="category-head">
          <a href="#{{ collection.title }}" class="categories-link-capsule categories-link-capsule-title">
            {{ collection.title }}
          </a>
        </h3>
        <ul>
          {% for post_id in collection.ids %}
            {% assign post = site.posts | where: "page_id", post_id | first %}
            {% assign post_date = post.date | date: '%s' | plus: 0 %}
            {% if post %}
              {% if site_time >= post_date or site.debug == true %}
                <li
                  class="search-entry"
                  data-search="{{ group.title | downcase }} {{ collection.title | downcase }} {{ post.title | downcase }} {{ post.date | date: '%Y %m %d %Y-%m-%d %B %b' | downcase }} post {{ post.page_id }}"
                  data-index-keys="{{ group.title | slugize }}|{{ collection.title | slugize }}"
                  data-year="{{ post.date | date: '%Y' }}"
                  data-month="{{ post.date | date: '%m' }}"
                  data-day="{{ post.date | date: '%d' }}"
                  data-page-id="{{ post.page_id }}"
                >
                  <h3>
                    <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}" class="categories-link-capsule categories-link-capsule-content">
                      {{ post.title }}
                    </a><br>
                    <small class="post-meta">#{{ post.page_id }} - </small><time>{{ post.date | date: "%d %b %Y" }}</time>
                  </h3>
                </li>
              {% endif %}
            {% endif %}
          {% endfor %}
        </ul>
      </div>
    {% endfor %}
  </div>
{% endfor %}
