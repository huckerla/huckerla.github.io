---
permalink: /
title: "Hey, I'm Laura!"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I’m a PhD student in mathematical statistics at Humboldt-Universität zu Berlin, supervised by [Markus Reiß](https://www.mathematik.hu-berlin.de/de/forschung/forschungsgebiete/stochastik/stoch-employees/mreiss), and a research assistant in the group of [Alexandra Carpentier](https://sites.google.com/site/alexandracarpentierresearch/home) at Universität Potsdam, funded by the collaborative research centre [SFB 1294](https://www.sfb1294.de) on *Data Assimilation*. Previously, I was a member of Project 2 of the DFG research unit [FOR 5381](https://for5381.uni-freiburg.de/en/research-unit-5381/), *Mathematical Statistics in the Information Age*. 

My research focuses on iterative algorithms, particularly (conjugate) gradient methods for statistical inverse problems, with an emphasis on early stopping to achieve both statistical accuracy and computational efficiency. I’m also interested in the spectral properties of high-dimensional random matrices, a passion that began with my Master’s thesis under the supervision of [Martin Wahl](https://ekvv.uni-bielefeld.de/pers_publ/publ/PersonDetail.jsp?personId=397650776) and continued in my work on principal component regression.

I enjoy connecting mathematical theory with practical statistical applications, exploring how theoretical insights can improve real-world algorithms.
Feel free to [contact me](mailto:huckerla@math.hu-berlin.de) to discuss research ideas, collaborations, or questions about early stopping, iterative methods or spectral analysis.

<div style="text-align: center;">
  <a href="https://xkcd.com/552/">
    <img src="/images/xkcd/correlation.png" alt="Sorry, you should see a comic here :(" width="450" style="margin-top: 20px;">
  </a>
  <br><small>Comic by Randall Munroe, <a href="https://xkcd.com/552/">xkcd.com</a>, licensed under <a href="https://xkcd.com/license.html">CC BY-NC 2.5</a></small>
</div>

## Recent news

{% assign recent_news = site.news | sort: "date" | reverse %}
<div class="news-container">
  {% for item in recent_news limit: 2 %}
    <div class="news-row">
      <div class="pub-side">
        <div class="news-date-box">
          {{ item.date | date: "%m/%Y" }}
        </div>
        <button type="button" class="btn--research pub-button news-more" hidden>Show more</button>
      </div>
      <div class="news-text news-preview">
        {{ item.content | markdownify | remove: "<p>" | remove: "</p>" }}
      </div>
    </div>
  {% endfor %}
</div>

<p class="pub-more"><a href="{{ '/news/' | relative_url }}">More news →</a></p>

<script>
  document.querySelectorAll('.news-preview').forEach(function (text) {
    var button = text.closest('.news-row').querySelector('.news-more');
    text.classList.add('news-clamp');
    if (text.scrollHeight <= text.clientHeight + 1) {
      text.classList.remove('news-clamp');
      return;
    }
    button.hidden = false;
    button.addEventListener('click', function () {
      var clamped = text.classList.toggle('news-clamp');
      button.textContent = clamped ? 'Show more' : 'Show less';
    });
  });
</script>

## Selected publications

{% assign selected_publications = site.publications | where: "selected", true | sort: "date" | reverse %}
<div class="news-container">
  {% for post in selected_publications %}
    <div class="news-row">
      <div class="pub-side">
        <div class="news-date-box">
          {{ post.date | date: "%Y" }}
        </div>
        {% if post.paperurl contains "arxiv.org" %}
          <a href="{{ post.paperurl | replace: '/pdf/', '/abs/' }}" class="btn--preprint pub-button">arXiv</a>
        {% endif %}
      </div>
      <div class="news-text">
        <a href="{{ post.link }}" class="pub-title">{{ post.title }}</a>
        <span class="pub-venue">{{ post.authors }} · {{ post.venue }}</span>
      </div>
    </div>
  {% endfor %}
</div>

<p class="pub-more"><a href="{{ '/publications/' | relative_url }}">All publications →</a></p>