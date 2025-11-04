---
title: 'Qui sommes-nous'
process:
    markdown: true
    twig: true
content:
    items: '@self.children'
    order:
        by: name
        dir: asc
---

{% for p in page.collection %}
<a href=" {{ p.url }}">{{ p.title }}<a>
{% endfor %}