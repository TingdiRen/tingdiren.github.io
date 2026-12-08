---
layout: page
permalink: /zh/publications/
title: 论文
lang: zh
en_url: /publications/
zh_url: /zh/publications/
description: 工作论文与已发表论文。论文标题保留原文。
nav: false
---

{% include bib_search.liquid %}

<div class="publications">
  <h2 class="pub-group">工作论文</h2>
  {% bibliography --group_by none --query @unpublished %}

  <h2 class="pub-group">早期工作（计算机视觉）</h2>
  {% bibliography --group_by none --query @article %}
</div>
