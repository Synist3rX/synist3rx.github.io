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

<p class="tabs-textcolor">Colecciones:</p>
<ul class="collection-index">
  {% for group in page.vault_groups %}
    <li class="categories-link-mark">
      <a href="#{{ group.title }}" class="categories-link-capsule">
        {{ group.title }}
      </a>
      <ul>
        {% for collection in group.collections %}
          <li class="categories-link-mark">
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

{% assign site_time = site.time | date: '%s' | plus: 0 %}
{% for group in page.vault_groups %}
  <div class="category-group">
    <div id="{{ group.title }}"><br></div>
    <h2 class="category-head">
      <a href="#{{ group.title }}" class="categories-link-capsule categories-link-capsule-title">
        {{ group.title }}
      </a>
    </h2>
    {% for collection in group.collections %}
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
              <li>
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
    {% endfor %}
  </div>
{% endfor %}
