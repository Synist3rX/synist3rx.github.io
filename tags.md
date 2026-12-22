---
layout: page
permalink: /Tags
title: Tags
description: Lista de Tags.
page_id: 0
---

{% include search-filter.html
  input_id="tags-search-input"
  clear_id="tags-search-clear"
  status_id="tags-search-status"
  placeholder="Tag1, Tag2, 2026, diciembre, 16, #10,21,26-31"
  entry_selector=".search-entry"
  group_selector=".search-group"
  index_selector=".search-index-entry"
  wrapper_class="search-page-search"
  result_singular="resultado encontrado"
  result_plural="resultados encontrados"
%}

{% assign site_tags_sort = site.tags | sort %}
<div class="search-page-content">
<p class="tabs-textcolor">Tags:</p>
<ul class="tag-column-list-3">
  {% for tag in site_tags_sort %}
    <li class="tags-link-mark search-index-entry" data-index-key="{{ tag | first | slugize }}">
      <a href="#{{ tag | first | slugize }}" class="tags-link-capsule">
        {{ tag | first }}
      </a>
    </li>
  {% endfor %}

  <script>
    (function () {
      var selectedHeading;
      var selectedIndex;

      function sortTagIndex() {
        var tagList = document.querySelector(".tag-column-list-3");
        var entries = Array.prototype.slice.call(
          tagList.querySelectorAll(".search-index-entry")
        );

        entries.sort(function (a, b) {
          var aKey = a.dataset.indexKey.toLowerCase();
          var bKey = b.dataset.indexKey.toLowerCase();
          return aKey < bKey ? -1 : (aKey > bKey ? 1 : 0);
        });

        entries.forEach(function (entry) {
          tagList.appendChild(entry);
        });
      }

      function highlightSelectedTag() {
        if (selectedHeading) {
          selectedHeading.classList.remove("is-selected");
          selectedHeading.querySelector("a").removeAttribute("aria-current");
        }
        if (selectedIndex) {
          selectedIndex.classList.remove("is-selected");
          selectedIndex.querySelector("a").removeAttribute("aria-current");
        }

        var hash = window.location.hash.slice(1);
        if (!hash) {
          selectedHeading = null;
          selectedIndex = null;
          return;
        }

        var tagSlug = decodeURIComponent(hash);
        var target = document.getElementById(tagSlug);
        var group = target && target.closest(".tags-group");
        selectedHeading = group && group.querySelector(".tag-head");
        selectedIndex = null;
        var indexEntries = document.querySelectorAll("[data-index-key]");

        for (var i = 0; i < indexEntries.length; i++) {
          if (indexEntries[i].dataset.indexKey === tagSlug) {
            selectedIndex = indexEntries[i];
            break;
          }
        }

        if (selectedHeading) {
          selectedHeading.classList.add("is-selected");
          selectedHeading.querySelector("a").setAttribute("aria-current", "true");
        }
        if (selectedIndex) {
          selectedIndex.classList.add("is-selected");
          selectedIndex.querySelector("a").setAttribute("aria-current", "true");
        }
      }

      function initTagPage() {
        sortTagIndex();
        highlightSelectedTag();
      }

      window.addEventListener("hashchange", highlightSelectedTag);
      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", initTagPage);
      } else {
        initTagPage();
      }
    })();
  </script>
</ul>
<div><br><hr><br></div>
</div>
{% for tag in site_tags_sort %}
  <div class="tags-group search-group">
    {% capture tag_name %}{{ tag | first }}{% endcapture %}
    <div id="{{ tag_name | slugize }}"><br></div>
    <h2 class="tag-head">
      <a href="#{{ tag_name | slugize }}" class="tags-link-capsule tags-link-capsule-title">
        {{ tag_name }}
      </a>
    </h2>
    <ul>
      {% assign site_time = site.time | date: '%s' | plus: 0 %}
      {% for post in site.tags[tag_name] %}
        {% assign post_date = post.date | date: '%s' | plus: 0 %}
        {% if site_time >= post_date or site.debug == true %}
          <li
            class="search-entry"
            data-search="{{ tag_name | downcase }} {{ post.title | downcase }} {{ post.date | date: '%Y %m %d %Y-%m-%d %B %b' | downcase }} post {{ post.page_id }}"
            data-index-keys="{{ tag_name | slugize }}"
            data-year="{{ post.date | date: '%Y' }}"
            data-month="{{ post.date | date: '%m' }}"
            data-day="{{ post.date | date: '%d' }}"
            data-page-id="{{ post.page_id }}"
          >
            <h3>
                <a href="{{ post.url | prepend: site.baseurl | replace: '//', '/' }}" class="tags-link-capsule tags-link-capsule-content">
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
