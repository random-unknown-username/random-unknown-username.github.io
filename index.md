---
layout: default
title: Home
---

<section class="hero">
  <p class="eyebrow">security research · tooling · devlogs</p>

  <h1>I build weird tools for weird bugs.</h1>

  <p class="hero-text">
    Notes on protobuf, bug bounty, reverse engineering, and security tools I wish existed.
  </p>
</section>

<section class="posts">
  <h2>latest posts</h2>

  {% for post in site.posts %}
    <a class="post-card" href="{{ post.url | relative_url }}">
      <div>
        <p class="post-card-date">{{ post.date | date: "%b %d, %Y" }}</p>
        <h3>{{ post.title }}</h3>
        <p>{{ post.excerpt | strip_html | truncate: 150 }}</p>
      </div>

      <span class="read-more">read →</span>
    </a>
  {% endfor %}
</section>