---
layout: page
title: 频道
description: 按内容主题浏览全站资源频道
keywords: 频道, 标签, 启蒙资源
comments: false
menu: 频道
permalink: /tags/
---

{% assign cat_names = '英语启蒙,数理思维,原版教材,绘本童谣,文体科普,国学启蒙,影视动漫,经验分享' | split: ',' %}
{% assign sorted_tags = site.tags | sort %}
<section class="container posts-content">
<div class="post-cate">
  <ul class="list-group">
  {% for tag in sorted_tags %}
  {% unless cat_names contains tag[0] %}
    <li class="list-group-item">
      <a href="#{{ tag[0] }}">{{ tag[0] }}</a>
      <span class="badge">{{ tag.last | size }}</span>
    </li>
  {% endunless %}
  {% endfor %}
  </ul>
</div>
{% for tag in sorted_tags %}
{% unless cat_names contains tag[0] %}
<h3 id="{{ tag[0] }}">{{ tag[0] }} <small>({{ tag.last | size }})</small></h3>
<ol class="posts-list">
{% for post in tag.last %}
<li class="posts-list-item">
  <span class="posts-list-meta">{{ post.date | date:"%Y-%m-%d" }}</span>
  <a class="posts-list-name" href="{{ site.url }}{{ post.url }}">{{ post.title }}</a>
</li>
{% endfor %}
</ol>
{% endunless %}
{% endfor %}
</section>
<!-- /section.content -->
