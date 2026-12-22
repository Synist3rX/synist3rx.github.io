---
layout: page
permalink: /Categories
title: Categories
description: Lista de Categorías.
page_id: 0
---

{% include search-filter.html
  input_id="categories-search-input"
  clear_id="categories-search-clear"
  status_id="categories-search-status"
  placeholder="Categoría1, Categoría2, 2026, diciembre, 16, #10,21,26-31"
  entry_selector=".search-entry"
  group_selector=".search-group"
  index_selector=".search-index-entry"
  wrapper_class="search-page-search"
  result_singular="resultado encontrado"
  result_plural="resultados encontrados"
%}

{% assign site_categories_sort = site.categories | sort %}
<div class="search-page-content">
<p class="tabs-textcolor">Categorías:</p>
<ul class="tag-column-list-2">
  {% for category in site_categories_sort %}
    <li class="categories-link-mark search-index-entry" data-index-key="{{ category | first | slugize }}">
      <a href="#{{ category | first | slugize }}" class="categories-link-capsule">
        {{category | first }}
      </a>
    </li>
  {% endfor %}
</ul>
<script>
  (function () {
    var selectedHeading;
    var selectedIndex;

    function highlightSelectedCategory() {
      if (selectedHeading) {
        selectedHeading.classList.remove("is-selected");
        selectedHeading.querySelector("a").removeAttribute("aria-current");
      }
      if (selectedIndex) {
        selectedIndex.classList.remove("is-selected");
        selectedIndex.querySelector("a").removeAttribute("aria-current");
      }

      var categorySlug = decodeURIComponent(window.location.hash.slice(1));
      if (!categorySlug) {
        selectedHeading = null;
        selectedIndex = null;
        return;
      }

      var target = document.getElementById(categorySlug);
      selectedHeading = target && target.nextElementSibling;
      selectedIndex = null;
      var indexEntries = document.querySelectorAll("[data-index-key]");

      for (var i = 0; i < indexEntries.length; i++) {
        if (indexEntries[i].dataset.indexKey === categorySlug) {
          selectedIndex = indexEntries[i];
          break;
        }
      }

      if (selectedHeading && selectedHeading.classList.contains("category-head")) {
        selectedHeading.classList.add("is-selected");
        selectedHeading.querySelector("a").setAttribute("aria-current", "true");
      } else {
        selectedHeading = null;
      }
      if (selectedIndex) {
        selectedIndex.classList.add("is-selected");
        selectedIndex.querySelector("a").setAttribute("aria-current", "true");
      }
    }

    window.addEventListener("hashchange", highlightSelectedCategory);
    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", highlightSelectedCategory);
    } else {
      highlightSelectedCategory();
    }
  })();
</script>
<div><br><hr><br></div>
</div>
{% for category in site_categories_sort %}
  <div class="category-group search-group">
    {% capture category_name %}{{ category | first }}{% endcapture %}
    <div id="{{ category_name | slugize }}"><br></div>
    <h2 class="category-head">
      <a href="#{{ category_name | slugize }}" class="categories-link-capsule categories-link-capsule-title">
        {{ category_name }}
      </a>
    </h2>
    <ul>
      {% assign site_time = site.time | date: '%s' | plus: 0 %}
      {% for post in site.categories[category_name] %}
        {% assign post_date = post.date | date: '%s' | plus: 0 %}
        {% if site_time >= post_date or site.debug == true %}
          <li
            class="search-entry"
            data-search="{{ category_name | downcase }} {{ post.title | downcase }} {{ post.date | date: '%Y %m %d %Y-%m-%d %B %b' | downcase }} post {{ post.page_id }}"
            data-index-keys="{{ category_name | slugize }}"
            data-year="{{ post.date | date: '%Y' }}"
            data-month="{{ post.date | date: '%m' }}"
            data-day="{{ post.date | date: '%d' }}"
            data-page-id="{{ post.page_id }}"
          >
            <h3>
                <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}" class="categories-link-capsule categories-link-capsule-content">
                  {{post.title}}
                </a><br>
                <small class="post-meta">#{{ post.page_id }} - </small><time>{{ post.date | date:"%d %b %Y" }}</time>
            </h3>
          </li>
        {% endif %}
      {% endfor %}
    </ul>
  </div>
{% endfor %}
