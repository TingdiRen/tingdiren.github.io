---
layout: page
permalink: /publications/
title: Publications
lang: en
en_url: /publications/
zh_url: /zh/publications/
description: Working papers and publications.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

<div class="publications">
  <h2 class="pub-group">Working Papers</h2>
  {% bibliography --group_by none --query @unpublished %}

  <h2 class="pub-group">Earlier Work (Computer Vision)</h2>
  {% bibliography --group_by none --query @article %}
</div>
