---
layout: page
title: 标签
description: 按内容主题浏览全站资源标签
keywords: 标签, 启蒙资源
comments: false
menu: 标签
permalink: /tags/
---

{% assign cat_names = '英语启蒙,数理思维,原版教材,绘本童谣,文体科普,国学启蒙,影视动漫,经验分享' | split: ',' %}
{% capture tagline %}{% for tag in site.tags %}{% unless cat_names contains tag[0] %}{{ tag.last | size | plus: 10000 }}:{{ tag[0] }},{% endunless %}{% endfor %}{% endcapture %}
{% assign sorted_tags = tagline | split: ',' | sort | reverse %}
<section class="container posts-content">
<div class="post-cate" style="display:flex;flex-wrap:wrap;gap:6px 8px;">
{% for item in sorted_tags %}
{% assign parts = item | split: ':' %}
{% assign count = parts[0] | minus: 10000 %}
  <a href="{{ site.url }}/tags/{{ parts[1] }}/" title="{{ parts[1] }}相关文章列表" style="display:inline-block;padding:3px 10px;border:1px solid #d3d3d3;border-radius:12px;background-color:#f5f8fc;font-size:14px;text-decoration:none;color:#24292e;">
    {{ parts[1] }} <span class="badge" style="background-color:#a0c3e8;">{{ count }}</span>
  </a>
{% endfor %}
</div>
</section>
<!-- /section.content -->
