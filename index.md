---
layout: home
author_profile: true
header:
  overlay_image: /assets/images/header-bg.jpg
  overlay_filter: 0.5
  caption: "Photo credit: [**Unsplash**](https://unsplash.com)"
  actions:
    - label: "Read the Blog"
      url: "/blog/"
excerpt: "Senior Software Architect & Digital Strategist. Exploring the intersection of technology, design, and professional development."
---

Welcome to my professional blog. Here I share insights on software architecture, digital strategy, and the future of web development.

## Featured Posts

{% for post in site.posts limit:3 %}
  {% include archive-single.html %}
{% endfor %}

<div class="text-center">
  <a href="/blog/" class="btn btn--primary btn--large">View All Posts</a>
</div>
