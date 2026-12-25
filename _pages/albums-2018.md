---
permalink: /albums/2018/
title: "2018 Albums"
layout: default
author_profile: false
---

{% assign lists = site.data.albums_2018.lists %}
{% capture covers %}{{ base_path }}/images/albums/2018{% endcapture %}

<div class="home-wrapper">
  <h1 class="page__title">2018 Albums</h1>

  <div class="page__content">
    <p class="cover-lede">Three lists from my year in music, each album with its genre and country of origin. Covers link to Spotify.</p>

    <p class="cover-jump">
      {% for list in lists %}<a href="#{{ list.id }}">{{ list.title | split: ":" | first }}</a>{% endfor %}
    </p>

    {% for list in lists %}
      <h2 id="{{ list.id }}">{{ list.title }}</h2>
      <ol class="cover-grid">
        {% for a in list.albums %}
          {% capture art %}
            {% if a.covers %}
              <span class="cover-art cover-art--pair">
                {% for c in a.covers %}<img src="{{ covers }}/{{ c }}.webp" alt="" width="400" height="400" loading="lazy" decoding="async">{% endfor %}
              </span>
            {% else %}
              <span class="cover-art"><img src="{{ covers }}/{{ a.spotify }}.webp" alt="" width="400" height="400" loading="lazy" decoding="async"></span>
            {% endif %}
          {% endcapture %}
          {% capture text %}
            <span class="cover-text">
              <span class="cover-rank">{{ a.rank }}</span>
              <span class="cover-names">
                <span class="cover-artist">{{ a.artist | escape }}</span>
                <span class="cover-album">{{ a.album | escape }}</span>
                {% if a.note %}<span class="cover-meta">{{ a.note | escape }}</span>{% endif %}
              </span>
            </span>
            <span class="cover-facts">
              {% if a.country or a.year %}<span class="cover-origin">{{ a.country | escape }}{% if a.country and a.year %}<span class="cover-dot" aria-hidden="true">·</span>{% endif %}{{ a.year }}</span>{% endif %}
              {% if a.genres %}<span class="cover-genres">{% for g in a.genres %}<span class="cover-genre">{{ g | escape }}</span>{% unless forloop.last %}<span class="cover-comma">, </span>{% endunless %}{% endfor %}</span>{% endif %}
            </span>
          {% endcapture %}
          <li>
            {% if a.spotify %}
              <a class="cover-card" href="https://open.spotify.com/album/{{ a.spotify }}">{{ art }}{{ text }}</a>
            {% else %}
              <span class="cover-card">{{ art }}{{ text }}</span>
            {% endif %}
          </li>
        {% endfor %}
      </ol>
    {% endfor %}

    <p class="album-back"><a href="{{ base_path }}/miscellaneous/">Back to Misc.</a></p>
  </div>
</div>
