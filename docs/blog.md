---
layout: default
title: Blog
description: 'Updates on our life, travels and work'
---

## Blog Posts

Sharing about travel, life and projects — just for fun and on no defined schedule.

Personal posts will be shared here, while work-specific articles will be posted on Substack. [Subscribe to either or both at the bottom of this page.](#subscribe){: target="_top" }

<div class="post-controls">
  <div class="post-filters" role="group" aria-label="Filter posts by category">
    <button type="button" class="post-filter is-active" data-filter="all" aria-pressed="true">All</button>
    {% assign sorted_categories = site.categories | sort %}
    {% for category in sorted_categories %}
      {% capture category_name %}{{ category | first }}{% endcapture %}
      <button type="button" class="post-filter" data-filter="{{ category_name | slugify }}" aria-pressed="false">{{ category_name | capitalize }}</button>
    {% endfor %}
  </div>
  <div class="post-sort" role="group" aria-label="Sort posts by date">
    <button type="button" class="post-sort-button is-active" data-sort="desc" aria-pressed="true">Newest</button>
    <button type="button" class="post-sort-button" data-sort="asc" aria-pressed="false">Oldest</button>
  </div>
</div>

<div class="post-list">
{% for post in site.posts %}
  {% capture post_categories %}{% for category in post.categories %}{{ category | slugify }} {% endfor %}{% endcapture %}
  <article class="post-item" data-categories="{{ post_categories | strip }}" data-date="{{ post.date | date_to_xmlschema }}">
    <a href="{{ site.baseurl }}{{ post.url }}" target="_top">{{ post.title }}</a>
    <span class="post-date">
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d %b %Y" }}</time>
    </span>
    {% for category in post.categories %}
      <span class="post-category-label">{{ category | capitalize }}</span>
    {% endfor %}
    <p class="post-excerpt">{{ post.excerpt | strip_html | normalize_whitespace }}</p>
  </article>
{% endfor %}
</div>

<p class="post-empty" hidden>No posts in this category yet.</p>

{% include blog-posts.html %}

---

### Subscribe {#subscribe}

Subscribe to personal posts (via email):

<div class="iframe-wrapper">
<iframe src="https://docs.google.com/forms/d/e/1FAIpQLSfdIcwi-4-jpWPz4mZ2jnFxgVJ6rP2vkp-ZXjoBrSlkE03A9A/viewform?embedded=true" width="640" height="450" frameborder="0" marginheight="0" marginwidth="0">Loading…</iframe>
</div>

Subscribe to work-specific blog (via Substack):

<div class="iframe-wrapper">
<iframe src="https://consultthedata.substack.com/embed" width="480" height="320" style="border:1px solid #EEE; background:white;" frameborder="0" scrolling="no"></iframe>
</div>
