---
permalink: /miscellaneous/
title: "Miscellaneous"
layout: default
author_profile: false
---

{% comment %}Artists link to their official pages; Wikipedia only where there is none (Grieg) or it was down (A Perfect Circle).{% endcomment %}
{% assign wiki = "https://en.wikipedia.org/wiki" %}

<div class="home-wrapper">
  <h1 class="page__title">Miscellaneous</h1>

  <div class="page__content">

    <h2>Music</h2>
    <p>
      I am a huge metal fan, but I listen to (almost) everything: rock, jazz, country,
      classical, pop, rap.
    </p>
    <p>
      For almost six years I listened to one complete new album every day. It was hard to
      keep up during my PhD, but I recently brought the habit back.{% if site.data.albums and site.data.albums.size > 0 %}
      I keep a <a href="{{ base_path }}/albums/">log of it here</a>.{% endif %}
    </p>
    <p>Year-end lists: {% for y in site.data.album_years %}<a href="{{ base_path }}/albums/{{ y }}/">{{ y }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}.</p>

    <p>Some favorites:</p>
    <ul class="misc-artists">
      <li>
        <span class="misc-genre">Post-metal:</span>
        <a href="https://www.churchofra.com/">Amenra</a>,
        <a href="https://www.neurosis.com/">Neurosis</a>
      </li>
      <li>
        <span class="misc-genre">Black metal:</span>
        <a href="https://www.gaerea.com/">Gaerea</a>,
        <a href="https://misthyrming.bandcamp.com/">Misþyrming</a>
      </li>
      <li>
        <span class="misc-genre">Progressive:</span>
        <a href="https://opeth.com/">Opeth</a>,
        <a href="https://www.toolband.com/">Tool</a>,
        <a href="{{ wiki }}/A_Perfect_Circle">A Perfect Circle</a>,
        <a href="https://dreamtheater.net/">Dream Theater</a>
      </li>
      <li>
        <span class="misc-genre">Post-rock:</span>
        <a href="https://cstrecords.com/pages/artist/godspeed-you-black-emperor">Godspeed You! Black Emperor</a>,
        <a href="https://bruitofficial.bandcamp.com/">BRUIT ≤</a>
      </li>
      <li>
        <span class="misc-genre">Everything else:</span>
        <a href="https://avatarmetal.com/">Avatar</a>,
        <a href="https://www.mychemicalromance.com/">My Chemical Romance</a>,
        <a href="https://www.lunasea.jp/">Luna Sea</a>,
        <a href="https://www.orvillepeck.com/">Orville Peck</a>,
        <a href="https://www.bobdylan.com/">Bob Dylan</a>,
        <a href="{{ wiki }}/Edvard_Grieg">Grieg</a>
      </li>
    </ul>

    <p>
      My all-time favorite is still <a href="https://www.cultofluna.com/">Cult of Luna</a>,
      live at the Scala:
    </p>

    <div class="embed-player embed-player--video">
      <iframe src="https://www.youtube-nocookie.com/embed/ieErvPXlJzI?start=2378"
              title="Cult of Luna, Live at the Scala (full show) on YouTube"
              width="560" height="315" frameborder="0" loading="lazy"
              allowfullscreen
              allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              referrerpolicy="strict-origin-when-cross-origin"></iframe>
    </div>

    <div class="embed-player">
      <iframe src="https://open.spotify.com/embed/playlist/1n4GqIwZ6RLsOu8ekbXp2k?utm_source=generator"
              title="Metal playlist on Spotify"
              width="100%" height="352" frameborder="0" loading="lazy"
              allowfullscreen
              allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"></iframe>
    </div>

    <h2>Also</h2>
    <ul>
      <li>I have a cat. Her name is Raven.</li>
      <li>I do pottery sometimes.</li>
    </ul>

  </div>
</div>
