---
title: "Tools"
description: "설치 없이 브라우저에서 바로 쓰는 무료 웹 도구 모음 — 3키·노브 매크로 패드 설정, 직장케미 게임 등"
permalink: /tools/
layout: archive
author_profile: false
sitemap:
  changefreq: monthly
  priority: 0.7
---
{%- comment -%}
  One tile for every page that sets `tool: true` in its front matter, ordered
  by `order`. A tool is a standalone page (layout: null) with its own UI, so
  it carries its own title/summary/eyebrow fields for this list.
{%- endcomment -%}
{%- assign tools = site.pages | where: "tool", true | sort: "order" -%}
<p class="archive-header__lede">직접 쓰려고 만든 웹 도구입니다. 설치할 것 없이 브라우저에서 바로 열면 됩니다.</p>
<div class="tile-grid">
  {%- for t in tools %}
  <article class="tile tile--default">
    {%- if t.eyebrow %}<p class="tile__eyebrow">{{ t.eyebrow }}</p>{% endif %}
    <h2 class="tile__title no_toc"><a href="{{ t.url | relative_url }}">{{ t.title }}</a></h2>
    <p class="tile__excerpt">{{ t.summary | default: t.description }}</p>
  </article>
  {%- endfor %}
</div>
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "CollectionPage",
  "@id": "{{ page.url | absolute_url }}#page",
  "name": "Tools",
  "url": "{{ page.url | absolute_url }}",
  "description": {{ page.description | jsonify }},
  "inLanguage": "ko-KR",
  "mainEntity": {
    "@type": "ItemList",
    "itemListElement": [
      {%- for t in tools %}
      { "@type": "ListItem", "position": {{ forloop.index }}, "url": "{{ t.url | absolute_url }}", "name": {{ t.title | jsonify }} }{% unless forloop.last %},{% endunless %}
      {%- endfor %}
    ]
  }
}
</script>
