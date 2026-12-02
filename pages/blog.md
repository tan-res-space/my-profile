---
layout: page
title: Blog
subtitle: Short notes on my posts on X and LinkedIn, with links to the originals.
permalink: /pages/blog/
description: "Index of Tanmoy Roy's posts on X and LinkedIn about small language models, fine-tuning, compression and applied AI, with a short summary and links to each."
---

Each entry is a short summary of one of my posts, with links to the original on
<a href="https://x.com/search_cont" rel="noopener">X</a> and
<a href="https://www.linkedin.com/in/tanmoy-roy-328b592b/" rel="noopener">LinkedIn</a>.
Where I posted the same topic on both, the entry links to both. Newest first.

<ul class="post-list">
  {% for post in site.posts %}
  <li>
    <div class="post-list-meta">{{ post.date | date: "%B %-d, %Y" }}</div>
    <a href="{{ post.url | relative_url }}" class="post-list-title">{{ post.title }}</a>
    <p class="post-list-excerpt">{{ post.content | strip_html | truncate: 220 }}</p>
    <p class="post-list-links">
      {% for l in post.links %}<a href="{{ l.url }}" rel="noopener" target="_blank">{{ l.name }}</a>{% unless forloop.last %} &middot; {% endunless %}{% endfor %}
    </p>
  </li>
  {% endfor %}
</ul>
