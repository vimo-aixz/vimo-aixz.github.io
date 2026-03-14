---
layout: page
title: Historial de publicaciones
permalink: /archivo/
---

{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }} — [{{ post.title }}]({{ post.url }})
{% endfor %}
