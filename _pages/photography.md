---
layout: page
title: photography
permalink: /photography/
description: Travel, landscapes, and portraits.
nav: true
nav_order: 4
images:
  lightbox2: true
---

Photographs from my travels and everyday life. Select a photograph to open the full image, then use the arrows to browse its collection.

<nav aria-label="Photography collections">
  <ul style="display: flex; flex-wrap: wrap; gap: 0.5rem 1rem; list-style: none; padding: 0;">
    {% for collection in site.data.photography %}
      <li><a href="#{{ collection.id }}">{{ collection.title }}</a></li>
    {% endfor %}
  </ul>
</nav>

{% for collection in site.data.photography %}
<section aria-labelledby="{{ collection.id }}" style="margin-top: 2.5rem;">
  <h2 id="{{ collection.id }}" style="scroll-margin-top: 5rem;">{{ collection.title }}</h2>
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr)); gap: 1rem;">
    {% for photo in collection.photos %}
      {% capture photo_path %}/assets/img/photography/{{ collection.id }}/{{ photo.file }}{% endcapture %}
      {% capture thumbnail_path %}/assets/img/photography/{{ collection.id }}/thumbs/{{ photo.file }}{% endcapture %}
      <figure style="margin: 0;">
        <a
          href="{{ photo_path | relative_url }}"
          data-lightbox="{{ collection.id }}"
          data-title="{{ photo.caption | default: photo.alt | escape }}"
          style="display: block;"
        >
          <img
            src="{{ thumbnail_path | relative_url }}"
            alt="{{ photo.alt | escape }}"
            width="{{ photo.width }}"
            height="{{ photo.height }}"
            loading="lazy"
            decoding="async"
            style="display: block; width: 100%; height: auto; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 0.25rem;"
          >
        </a>
        {% if photo.caption %}
          <figcaption>{{ photo.caption }}</figcaption>
        {% endif %}
      </figure>
    {% endfor %}
  </div>
</section>
{% endfor %}
