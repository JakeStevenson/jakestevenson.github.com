---
layout: layouts/base.njk
title: Jake Stevenson
description: Tinkering and Growing
---

{% for post in collections.articles %}
<div class="row">
    <div class="col-md-12">
        <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
        {% if post.data.description %}<p>{{ post.data.description }}</p>{% endif %}
        <p><em>{{ post.date | date: "%Y-%m-%d" }}</em></p>
    </div>
</div>
{% endfor %}
