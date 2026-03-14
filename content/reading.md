---
layout: page
title: Lecturas sugeridas
permalink: /lecturas/
---

{% for item in site.reading %}
<h2>
    {{ item.title }}
</h2>
{{ item.content }}
{% endfor %}
