---
layout: archive
title: "Blog & Tutorials"
permalink: /blog/
author_profile: true
description: "Technical tutorials and research notes on TINTOlib, transforming tabular data into synthetic images (tabular-to-image), deep learning, PyTorch, explainable AI and applied machine learning."
excerpt: "Tutorials on TINTOlib, transforming tabular data into synthetic images, deep learning, PyTorch and applied machine learning."
---

{% include base_path %}

<!-- SEO metadata -->
<link rel="canonical" href="{{ site.url }}{{ page.url }}">
<meta name="robots" content="index,follow,max-image-preview:large">
<meta name="description" content="{{ page.description }}">

<!-- Open Graph metadata -->
<meta property="og:title" content="{{ page.title }} · Manuel Castillo-Cara">
<meta property="og:description" content="{{ page.description }}">
<meta property="og:type" content="website">
<meta property="og:url" content="{{ site.url }}{{ page.url }}">
<meta property="og:image" content="{{ site.url }}/images/profile.jpg">

<!-- Twitter Card metadata -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="{{ page.title }} · Manuel Castillo-Cara">
<meta name="twitter:description" content="{{ page.description }}">
<meta name="twitter:image" content="{{ site.url }}/images/profile.jpg">

<!-- JSON-LD structured data -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "name": {{ page.title | append: " — Manuel Castillo-Cara" | jsonify }},
  "url": "{{ site.url }}{{ page.url }}",
  "description": {{ page.description | jsonify }},
  "author": {
    "@type": "Person",
    "name": "Manuel Castillo-Cara",
    "url": "{{ site.url }}"
  },
  "publisher": {
    "@type": "Person",
    "name": "Manuel Castillo-Cara",
    "url": "{{ site.url }}"
  },
  "about": [
    "TINTOlib",
    "TINTO",
    "tabular data into synthetic images",
    "synthetic image generation",
    "tabular data",
    "spatial feature encoding",
    "deep learning",
    "computer vision",
    "convolutional neural networks",
    "hybrid neural networks",
    "PyTorch",
    "Scikit-Learn",
    "explainable artificial intelligence"
  ],
  "keywords": "TINTOlib, TINTO, tabular-to-image, tabular data into synthetic images, synthetic images, tabular data, spatial encoding, CNN, PyTorch, deep learning, hybrid neural networks, explainable AI",
  "mainEntity": [
    {% assign published_posts = site.posts | where_exp: "p", "p.published != false" %}
    {% for post in published_posts %}
    {
      "@type": "BlogPosting",
      "headline": {{ post.title | jsonify }},
      "url": "{{ site.url }}{{ post.url }}",
      "datePublished": "{{ post.date | date_to_xmlschema }}",
      "description": {{ post.description | default: post.excerpt | strip_html | jsonify }}
    }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ]
}
</script>

{% include blog-styles.html %}

{% assign published_posts = site.posts | where_exp: "p", "p.published != false" %}

<!-- Hero -->
<div class="blog-hero">
  <div class="blog-hero-icon">✍️</div>

  <div>
    <h1>Blog &amp; Tutorials</h1>

    <p>
      Technical tutorials, research notes and reproducible examples on
      TINTOlib, transforming tabular data into synthetic images (tabular-to-image), hybrid neural networks, explainable AI and applied
      deep learning.
    </p>

    <p style="margin: 0.35rem 0 0; font-size: 0.82rem; opacity: 0.8;">
      By Manuel Castillo-Cara, PhD — Researcher and Professor at UNED,
      developer of TINTO and TINTOlib.
    </p>
  </div>
</div>

<!-- Newest articles, set in _data/blog_new.yml -->
{% assign news = site.data.blog_new.posts %}
{% capture news_rows %}{% assign by_number = published_posts | sort: "post_number" %}{% for post in by_number %}{% if news contains post.post_number %}
  <li>
    <a href="{{ post.url | relative_url }}">
      <span class="bl-new">New</span>
      <span class="bl-news-text">
        <span class="bl-news-title">{{ post.title }}</span>
        <span class="bl-news-desc">{{ post.excerpt | default: post.description | strip_html | strip_newlines }}</span>
      </span>
    </a>
  </li>{% endif %}{% endfor %}{% endcapture %}
{% assign news_check = news_rows | strip %}
{% if news_check != "" %}
<section class="bl-news" id="bl-news" aria-labelledby="bl-news-title">
  <h2 id="bl-news-title">{{ site.data.blog_new.title }}</h2>
  <ul>{{ news_rows }}
  </ul>
</section>
{% endif %}

<!-- Complementary audiovisual resources, separate from the article index. -->
<aside class="blog-uned-resource" aria-label="Research and learning resources">
  <div>
    <strong>Resources</strong>
    <p>Complement these technical tutorials with scientific talks and seminars on the AI research ecosystem and TINTOlib, including video series on Canal UNED.</p>
  </div>
  <div class="blog-uned-links">
    <a href="{{ '/research-resources/' | relative_url }}">Explore research &amp; learning resources</a>
    <a href="{{ '/research-resources/' | relative_url }}#tintolib">TINTOlib videos</a>
  </div>
</aside>


<input type="search" id="bl-search" class="bl-search" placeholder="Search by title or keyword, for example leakage" aria-label="Search articles" autocomplete="off">

<div class="bl-chips" role="group" aria-label="Filter articles by topic">
  {% for topic in site.data.blog_topics %}
    {% assign matching = published_posts | where_exp: "p", "p.topics contains topic" %}
    <button type="button" class="bl-chip" aria-pressed="false" data-topic="{{ topic | slugify }}">{{ topic }} ({{ matching.size }})</button>
  {% endfor %}
</div>

{% assign ordered = published_posts | sort: "post_number" %}

<div id="bl-hub">
  <div class="bl-grid">
    {% for s in site.data.blog_series %}
      {% assign items = ordered | where: "series", s.id %}
      {% assign series_url = '/blog/series/' | append: s.id | append: '/' | relative_url %}
      <article class="bl-card" style="--serie: {{ s.color }};">
        <div class="bl-head" style="background: {{ s.color }};">
          {% include blog-icon.html id=s.id %}
          <div class="bl-head-text">
            <span class="bl-count">{{ items.size }} articles</span>
            <h2>{{ s.name }}</h2>
          </div>
        </div>
        <div class="bl-body">
          <span class="bl-about">{{ s.about }}</span>
          {% comment %}Four previews; the new articles of the series are always among them.{% endcomment %}
          {% assign fresh = 0 %}{% for post in items %}{% if news contains post.post_number %}{% assign fresh = fresh | plus: 1 %}{% endif %}{% endfor %}
          {% assign room = 4 | minus: fresh %}{% assign used = 0 %}
          {% for post in items %}
            {% assign is_new = false %}{% if news contains post.post_number %}{% assign is_new = true %}{% endif %}
            {% if is_new or used < room %}
              {% unless is_new %}{% assign used = used | plus: 1 %}{% endunless %}
              <a class="bl-preview" href="{{ post.url | relative_url }}" title="{{ post.title | escape }}">
                <span class="bl-badge">{{ post.post_number }}</span>
                <span class="bl-preview-title">{{ post.short_title | default: post.title }}</span>
                {% if is_new %}<span class="bl-new">New</span>{% endif %}
              </a>
            {% endif %}
          {% endfor %}
          <a class="bl-open" href="{{ series_url }}">{% if items.size > 4 %}See all {{ items.size }} articles{% else %}Open series{% endif %} &rarr;</a>
        </div>
      </article>
    {% endfor %}
  </div>

  {% for post in published_posts %}
    {% unless post.series %}
      {% include blog-row.html post=post %}
    {% endunless %}
  {% endfor %}
</div>

<div id="bl-results" hidden>
  <div class="bl-summary">
    <span id="bl-count" role="status" aria-live="polite"></span>
    <button type="button" class="bl-clear" id="bl-clear">Back to the series</button>
  </div>
  {% for post in ordered %}
    {% capture search %}{{ post.title }} {{ post.description }} {{ post.tags | join: " " }} {{ post.topics | join: " " }}{% endcapture %}
    {% include blog-row.html post=post filterable=true search=search %}
  {% endfor %}
</div>

<script>
(function () {
  "use strict";
  var input = document.getElementById("bl-search");
  var hub = document.getElementById("bl-hub");
  var results = document.getElementById("bl-results");
  var count = document.getElementById("bl-count");
  var news = document.getElementById("bl-news");
  var clear = document.getElementById("bl-clear");
  var chips = Array.prototype.slice.call(document.querySelectorAll(".bl-chip"));
  var rows = Array.prototype.slice.call(results.querySelectorAll(".bl-row"));
  var topic = "";

  function normalize(value) {
    return String(value || "").toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "").trim();
  }

  function apply() {
    var words = normalize(input.value).split(/\s+/).filter(Boolean);
    var active = words.length > 0 || topic !== "";
    var found = 0;
    rows.forEach(function (row) {
      var text = normalize(row.getAttribute("data-search"));
      var topics = row.getAttribute("data-topics").split(" ");
      var show = words.every(function (w) { return text.indexOf(w) !== -1; }) &&
                 (topic === "" || topics.indexOf(topic) !== -1);
      row.hidden = !show;
      if (show) { found += 1; }
    });
    chips.forEach(function (chip) {
      chip.setAttribute("aria-pressed", chip.getAttribute("data-topic") === topic ? "true" : "false");
    });
    hub.hidden = active;
    results.hidden = !active;
    if (news) { news.hidden = active; }
    count.textContent = found === 0 ? "No articles found." : found + " of " + rows.length + " articles";
  }

  function setTopic(value) {
    topic = value;
    var url = window.location.pathname + window.location.search + (topic ? "#" + topic : "");
    window.history.replaceState(null, "", url);
    apply();
  }

  function fromHash() {
    var hash = window.location.hash.replace(/^#/, "");
    topic = chips.some(function (c) { return c.getAttribute("data-topic") === hash; }) ? hash : "";
    apply();
  }

  input.addEventListener("input", apply);
  chips.forEach(function (chip) {
    chip.addEventListener("click", function () {
      var value = chip.getAttribute("data-topic");
      setTopic(value === topic ? "" : value);
    });
  });
  clear.addEventListener("click", function () { input.value = ""; setTopic(""); });
  window.addEventListener("hashchange", fromHash);
  fromHash();
}());
</script>
