---
layout: page
title: Products
description: Digital resources and products to support your next step.
permalink: /products/
---

Browse digital resources and products. Filter by format to find a video,
download, eBook, link, or community.

<div class="course-filters" role="group" aria-label="Filter products by format">
  <button type="button" class="course-filter" data-product-filter="all" aria-pressed="true">All products</button>
  <button type="button" class="course-filter" data-product-filter="video" aria-pressed="false">Videos</button>
  <button type="button" class="course-filter" data-product-filter="external_course" aria-pressed="false">External courses</button>
  <button type="button" class="course-filter" data-product-filter="download" aria-pressed="false">Downloads</button>
  <button type="button" class="course-filter" data-product-filter="pdf" aria-pressed="false">PDFs</button>
  <button type="button" class="course-filter" data-product-filter="ebook" aria-pressed="false">eBooks</button>
  <button type="button" class="course-filter" data-product-filter="link" aria-pressed="false">Links</button>
  <button type="button" class="course-filter" data-product-filter="community" aria-pressed="false">Communities</button>
  <button type="button" class="course-filter" data-product-filter="other" aria-pressed="false">Other</button>
</div>

<div id="product-list">
  {% assign products = site.opportunities | where: "type", "product" | sort: "title" %}
  {% for product in products %}
  <article class="course-card" data-product-card data-product-format="{{ product.format | default: 'other' | escape }}">
    {% if product.image %}
    <a class="no-hover" href="{{ product.url | relative_url }}" tabindex="-1">
      <div class="img-wrapper aspect-ratio sixteen-nine">
        {% include_cached components/hy-img.html img=product.image alt=product.title width=864 height=486 %}
      </div>
    </a>
    {% endif %}
    <p class="fine faded">{{ product.format | default: "digital product" | replace: "_", " " | capitalize }}{% if product.price == "paid" and product.price_display %} · {{ product.price_display | escape }}{% else %} · {{ product.price | default: "free" | capitalize }}{% endif %}</p>
    <h2><a href="{{ product.url | relative_url }}" class="flip-title">{{ product.title }}</a></h2>
    {% if product.description %}<p>{{ product.description }}</p>{% endif %}
    <p><a href="{{ product.url | relative_url }}">View product details</a></p>
  </article>
  {% else %}
  <p>New digital products will be shared here soon.</p>
  {% endfor %}
</div>

<script>
  document.querySelectorAll("[data-product-filter]").forEach((button) => {
    button.addEventListener("click", () => {
      const filter = button.dataset.productFilter;
      document.querySelectorAll("[data-product-filter]").forEach((filterButton) => {
        filterButton.setAttribute("aria-pressed", String(filterButton === button));
      });
      document.querySelectorAll("[data-product-card]").forEach((card) => {
        card.hidden = filter !== "all" && card.dataset.productFormat !== filter;
      });
    });
  });
</script>
