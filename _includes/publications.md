<h2>Publications</h2>

<div class="publications">
<ol class="bibliography media-list">

{% for link in site.data.publications.main %}

<li class="panel media-row">
  <div class="media-thumb-wrap">
    {% if link.image %}
    <img src="{{ link.image | relative_url }}" class="media-thumb" alt="{{ link.title }}">
    {% else %}
    <div class="media-placeholder" aria-hidden="true">
      <span>{{ link.conference_short | default: "Paper" }}</span>
    </div>
    {% endif %}
  </div>
  <div class="media-body">
    <h3><a href="{{ link.pdf }}" target="_blank" rel="noopener">{{ link.title }}</a></h3>
    <div class="author">{{ link.authors }}</div>
    <div class="periodical"><em>{{ link.conference }}</em></div>
    <div class="text-links">
      {% if link.pdf %}
      <a href="{{ link.pdf }}" target="_blank" rel="noopener">PDF</a>
      {% endif %}
      {% if link.code %}
      <a href="{{ link.code }}" target="_blank" rel="noopener">Code</a>
      {% endif %}
      {% if link.page %}
      <a href="{{ link.page }}" target="_blank" rel="noopener">Page</a>
      {% endif %}
      {% if link.bibtex %}
      <a href="{{ link.bibtex }}" target="_blank" rel="noopener">BibTeX</a>
      {% endif %}
    </div>
  </div>
</li>

{% endfor %}

</ol>
</div>
