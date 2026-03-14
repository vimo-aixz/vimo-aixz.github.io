---
layout: page
title: Estadística
tag: estadística
---

{% assign page_slug = page.tag | slugify %}

{% for post in site.posts %}
{% for tag in post.tags %}
{% assign tag_slug = tag | slugify %}
{% if tag_slug == page_slug %}
- [{{ post.title }}]({{ post.url }})
{% endif %}
{% endfor %}
{% endfor %}