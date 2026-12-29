---
layout: default
permalink: /blog/
title: blog
nav: true
nav_order: 4
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 10
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<div class="post">
  <header class="post-header">
    <h1 class="post-title blog-title">{{ site.blog_name | default: page.title }}</h1>
    {% if site.blog_description %}
      <p class="post-description">{{ site.blog_description }}</p>
    {% endif %}
  </header>

  <ul class="post-list">
    {% if paginator %}{% assign postlist = paginator.posts %}{% else %}{% assign postlist = site.posts %}{% endif %}

    {% for post in postlist %}
      {% assign year = post.date | date: '%Y' %}
      {% assign tags = post.tags | join: '' %}

      <li>
        <h2 class="post-title-link">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h2>
        <p class="post-meta">
          {{ post.date | date: '%B %-d, %Y' }}
          {% if post.external_source %}&nbsp; &middot; &nbsp; {{ post.external_source }}{% endif %}
        </p>
        {% if tags != '' %}
          <p class="post-tags">
            {% for tag in post.tags %}
              <a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}"
                ><i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}</a
              >
              {% unless forloop.last %}&nbsp;{% endunless %}
            {% endfor %}
          </p>
        {% endif %}
        {% if post.description %}
          <p class="post-blurb">{{ post.description }}</p>
        {% endif %}
      </li>
    {% endfor %}

  </ul>

{% if paginator %}
    {% include pagination.liquid %}
{% endif %}
</div>
