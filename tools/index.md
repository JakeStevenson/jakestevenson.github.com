---
layout: layouts/base.njk
title: Tools
description: Posts about tools I use
---

<div class="row">
{% for post in collections.tools reversed %}
    <div class="col-md-12">
        <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
        {% if post.data.description %}<p>{{ post.data.description }}</p>{% endif %}
        <p><em>{{ post.date | date: "%Y-%m-%d" }}</em></p>
    </div>
{% endfor %}
</div>

{% if collections.tools.length == 0 %}
<p>No tools posts yet.</p>
{% endif %}
