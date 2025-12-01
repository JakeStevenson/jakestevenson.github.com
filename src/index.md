---
title: Home
layout: layout.njk
---

# Blog Posts

{% for post in collections.posts | reverse %}
- [{{ post.data.title }}]({{ post.url }})
{% endfor %}
