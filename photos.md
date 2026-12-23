---
layout: homepage
title: Photos
permalink: /photos/
---

<section class="content-section">
  <h2>Outside Work</h2>
  <div class="panel">
    <p style="margin: 0;">Powered by good coffee, punk rock, and long drives.</p>
  </div>
</section>

<section class="content-section">
  <h2>Trip Photos</h2>
  {% if site.data.photos.photos and site.data.photos.photos.size > 0 %}
  <div class="photo-grid">
    {% for photo in site.data.photos.photos %}
    <figure class="photo-card panel">
      <button type="button" class="photo-trigger" data-src="{{ photo.image | relative_url }}" data-caption="{{ photo.title }}{% if photo.location %} — {{ photo.location }}{% endif %}{% if photo.date %} ({{ photo.date }}){% endif %}" aria-label="View {{ photo.title }}">
        <img src="{{ photo.image | relative_url }}" alt="{{ photo.title }}" loading="lazy" />
      </button>
      <figcaption class="photo-caption">
        <strong>{{ photo.title }}</strong>
        {% if photo.location or photo.date %}
        <span class="item-meta">
          {% if photo.location %}{{ photo.location }}{% endif %}{% if photo.location and photo.date %} &middot; {% endif %}{% if photo.date %}{{ photo.date }}{% endif %}
        </span>
        {% endif %}
      </figcaption>
    </figure>
    {% endfor %}
  </div>
  {% else %}
  <div class="panel photo-empty">
    <p style="margin: 0;">Photos coming soon.</p>
  </div>
  {% endif %}
</section>

<div id="lightbox" class="lightbox" hidden aria-hidden="true" role="dialog" aria-label="Photo preview">
  <button type="button" class="lightbox-close" aria-label="Close preview">&times;</button>
  <img id="lightbox-img" alt="" />
  <p id="lightbox-caption"></p>
</div>

<script>
  (function() {
    var box = document.getElementById('lightbox');
    var img = document.getElementById('lightbox-img');
    var cap = document.getElementById('lightbox-caption');
    if (!box || !img) return;
    function closeBox() {
      box.hidden = true;
      box.setAttribute('aria-hidden', 'true');
      img.removeAttribute('src');
    }
    document.querySelectorAll('.photo-trigger').forEach(function(btn) {
      btn.addEventListener('click', function() {
        img.src = btn.getAttribute('data-src');
        img.alt = btn.getAttribute('data-caption') || '';
        cap.textContent = btn.getAttribute('data-caption') || '';
        box.hidden = false;
        box.setAttribute('aria-hidden', 'false');
      });
    });
    box.addEventListener('click', function(e) {
      if (e.target === box || e.target.classList.contains('lightbox-close')) closeBox();
    });
    document.addEventListener('keydown', function(e) {
      if (e.key === 'Escape' && !box.hidden) closeBox();
    });
  })();
</script>
