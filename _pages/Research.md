---
layout: page
title: "Research"
permalink: /research/
redirect_from:
  - /Research.html
  - /publications/
description: "Research by Ali Isse on nuclear proliferation and counterproliferation, coercive diplomacy, and international security: dissertation, forthcoming work, papers under review, and works in progress."
---
{%- assign research = site.data.research -%}
<section aria-labelledby="dissertation-heading">
  <h2 id="dissertation-heading">Dissertation</h2>
  <p class="dissertation__title">{{ research.dissertation.title }}</p>
  <p class="dissertation__summary">{{ research.dissertation.summary }}</p>
</section>

{% for group in research.groups %}
<section class="entry-group" aria-labelledby="research-{{ forloop.index }}">
  <h2 id="research-{{ forloop.index }}">{{ group.title }}</h2>
  <ul class="entry-list">
    {%- for entry in group.entries %}
    {% include site/entry.html entry=entry %}
    {%- endfor %}
  </ul>
</section>
{% endfor %}

<p class="page__see-also">Conference presentations and invited talks are listed on the <a href="{{ '/talks/' | relative_url }}">Talks</a> page.</p>
