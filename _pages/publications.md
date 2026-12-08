---
layout: page
title: Publications
permalink: /publications
---
{% assign publications = site.data.publications | sort: 'year' | reverse %}
{% for item in publications %}
  {% include publication-item.html %}
{% endfor %}
