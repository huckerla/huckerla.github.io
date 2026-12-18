---
title: "Publications and Preprints"
layout: single
permalink: /publications/
author_profile: true
---

{% assign publications = site.publications | sort: "date" | reverse %}
<div class="news-container">
  {% for post in publications %}
    <div class="news-row">
      <div class="pub-side">
        <div class="news-date-box">
          {{ post.date | date: "%Y" }}{% if post.category == "preprint" %}+{% endif %}
        </div>
      </div>
      <div class="news-text">
        <a href="{{ post.link }}">{{ post.title }}</a>
        <span class="pub-venue">{{ post.authors }} · {{ post.venue }}{% if post.details %} {{ post.details }}{% endif %}</span>
        <div class="pub-links">
          {% if post.category == "publication" %}<a href="{{ post.link }}" class="btn--research pub-button">publication</a>{% endif %}
          {% if post.category == "preprint" %}<a href="{{ post.link }}" class="btn--preprint pub-button">preprint</a>{% endif %}
          {% if post.category == "report" %}<a href="{{ post.link }}" class="btn--report pub-button">report</a>{% endif %}
          {% if post.paperurl contains "arxiv.org" and post.category != "preprint" %}<a href="{{ post.paperurl | replace: '/pdf/', '/abs/' }}" class="btn--preprint pub-button">arXiv</a>{% endif %}
          {% if post.slides %}<a href="{{ post.slides }}" class="btn--research pub-button">slides</a>{% endif %}
          {% if post.github %}<a href="{{ post.github }}" class="btn--research pub-button">code</a>{% endif %}
          <button type="button" class="pub-cite-toggle" aria-expanded="false">full reference ▾</button>
        </div>
        <div class="pub-cite" hidden>{{ post.citation }}</div>
      </div>
    </div>
  {% endfor %}
</div>

<script>
  document.querySelectorAll('.pub-cite-toggle').forEach(function (button) {
    var cite = button.closest('.news-text').querySelector('.pub-cite');
    button.addEventListener('click', function () {
      cite.hidden = !cite.hidden;
      button.setAttribute('aria-expanded', String(!cite.hidden));
      button.textContent = cite.hidden ? 'full reference ▾' : 'full reference ▴';
    });
  });
</script>