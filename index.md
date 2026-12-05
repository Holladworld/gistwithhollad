---
layout: home
title: Hollad Esther
description: Opportunities, resources, and learning for your next step.
---

Hi, I'm **Hollad Esther**, also known as **gistwithhollad**.

I share opportunities and useful resources I find so more people can take
their next step. Explore the items below to learn more and find out how to
participate.

<p><a href="{{ '/courses/' | relative_url }}">Browse courses</a></p>

<h2 id="opportunities" class="hr-bottom">Opportunities and resources</h2>

{% assign opportunities = site.opportunities | sort: "title" %}
{% if opportunities.size > 0 %}
<ul class="related-posts">
  {% for opportunity in opportunities %}
  <li>
    {% if opportunity.image %}
    <a class="no-hover" href="{{ opportunity.url | relative_url }}" tabindex="-1">
      <div class="img-wrapper lead aspect-ratio sixteen-nine">
        {% include_cached components/hy-img.html img=opportunity.image alt=opportunity.title width=864 height=486 %}
      </div>
    </a>
    {% endif %}
    <h3><a href="{{ opportunity.url | relative_url }}" class="flip-title">{{ opportunity.title }}</a></h3>
    {% if opportunity.type %}<p class="faded fine">{{ opportunity.type | capitalize }}{% if opportunity.price %} · {{ opportunity.price | capitalize }}{% endif %}</p>{% endif %}
    {% if opportunity.description %}<p>{{ opportunity.description }}</p>{% endif %}
    <p><a href="{{ opportunity.url | relative_url }}">Learn more</a></p>
  </li>
  {% endfor %}
</ul>
{% else %}
<p>New opportunities and resources will be shared here soon.</p>
{% endif %}
