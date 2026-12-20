<section id="projects" class="content-section">
  <h2>Projects</h2>
  {% assign visible_projects = site.data.projects.featured | where_exp: "p", "p.hidden != true" %}
  <div class="media-list">
    {% for project in visible_projects %}
    <article class="panel panel-interactive media-row">
      <div class="media-thumb-wrap">
        {% if project.image %}
          {% assign thumb_src = project.image %}
          {% unless thumb_src contains '://' %}
            {% assign thumb_src = project.image | relative_url %}
          {% endunless %}
          {% if project.details %}
          <a href="{{ project.details | relative_url }}">
            <img src="{{ thumb_src }}" class="media-thumb" alt="{{ project.title }}" loading="lazy">
          </a>
          {% else %}
          <img src="{{ thumb_src }}" class="media-thumb" alt="{{ project.title }}" loading="lazy">
          {% endif %}
        {% else %}
          <div class="media-placeholder" aria-hidden="true">
            <span>{{ project.placeholder | default: "Project" }}</span>
          </div>
        {% endif %}
      </div>
      <div class="media-body">
        <h3>
          {% if project.details %}
          <a href="{{ project.details | relative_url }}">{{ project.title }}</a>
          {% elsif project.code %}
          <a href="{{ project.code }}" target="_blank" rel="noopener">{{ project.title }}</a>
          {% else %}
          {{ project.title }}
          {% endif %}
        </h3>
        <p class="project-summary">
          {% if project.summary %}
          {{ project.summary }}
          {% elsif project.bullets %}
          {{ project.bullets | first }}
          {% endif %}
        </p>
        <div class="text-links">
          {% if project.details %}
          <a href="{{ project.details | relative_url }}">Details</a>
          {% endif %}
          {% if project.report %}
          <a href="{{ project.report }}" target="_blank" rel="noopener">Report</a>
          {% endif %}
          {% if project.code %}
          <a href="{{ project.code }}" target="_blank" rel="noopener">GitHub</a>
          {% endif %}
          {% if project.paper %}
          <a href="{{ project.paper }}" target="_blank" rel="noopener">Paper</a>
          {% endif %}
        </div>
      </div>
    </article>
    {% endfor %}
  </div>
</section>
