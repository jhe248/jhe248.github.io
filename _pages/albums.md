---
permalink: /albums/
title: "Album a Day"
layout: default
author_profile: false
---

<div class="home-wrapper">
  <h1 class="page__title">Album a Day</h1>

  <div class="page__content">
    <p>
      One complete new album, every day. I kept this up for almost six years, lost it
      during my PhD, and recently brought it back. This is the log.
    </p>

    {% if site.data.albums and site.data.albums.size > 0 %}
      {% assign albums = site.data.albums | sort: "date" | reverse %}
      {% assign oldest = albums | last %}
      <p class="album-count">
        {{ albums.size }} {% if albums.size == 1 %}album{% else %}albums{% endif %}
        since {{ oldest.date | date: "%B %-d, %Y" }}.
      </p>

      {% assign current = "" %}
      {% for a in albums %}
        {% assign month = a.date | date: "%B %Y" %}
        {% if month != current %}
          {% unless forloop.first %}</ul>{% endunless %}
          <p class="wp-group">{{ month }}</p>
          <ul class="album-log">
          {% assign current = month %}
        {% endif %}
        <li>
          <time class="album-date" datetime="{{ a.date | date: '%Y-%m-%d' }}">{{ a.date | date: "%b %-d" }}</time>
          <div class="album-body">
            <p class="album-line">
              <span class="album-artist">{{ a.artist | escape }}</span>
              <span class="album-sep" aria-hidden="true">·</span>
              {% if a.link %}<a class="album-title" href="{{ a.link | escape }}">{{ a.album | escape }}</a>{% else %}<span class="album-title">{{ a.album | escape }}</span>{% endif %}
              {% if a.year %}<span class="album-year">({{ a.year }})</span>{% endif %}
            </p>
            {% if a.note %}<p class="album-note">{{ a.note | escape }}</p>{% endif %}
          </div>
        </li>
        {% if forloop.last %}</ul>{% endif %}
      {% endfor %}
    {% else %}
      <p class="album-count">The first entry is coming soon.</p>
    {% endif %}

    <p class="album-back"><a href="{{ base_path }}/miscellaneous/">Back to Misc.</a></p>
  </div>
</div>
