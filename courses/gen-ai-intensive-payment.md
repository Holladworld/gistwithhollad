---
layout: page
title: Choose a payment option
description: Select a currency for the 5-Day Gen AI Intensive Course with Google.
permalink: /courses/gen-ai-intensive-payment/
checkout_url_ngn:
checkout_url_usd:
---

This course costs **₦1,500**. Choose a secure checkout option below. The USD
price should be set to the equivalent of ₦1,500 in your Paystack or Flutterwave
checkout settings.

{% if page.checkout_url_ngn or page.checkout_url_usd %}
<ul>
  {% if page.checkout_url_ngn %}<li><a href="{{ page.checkout_url_ngn | escape }}" class="external">Pay ₦1,500 with Paystack or Flutterwave</a></li>{% endif %}
  {% if page.checkout_url_usd %}<li><a href="{{ page.checkout_url_usd | escape }}" class="external">Pay in USD</a></li>{% endif %}
</ul>
{% else %}
<p>Payment links are not connected yet. Please check back soon.</p>
{% endif %}

After payment, the payment provider should send you to the course. Note that
the Kaggle course itself is public, so this website cannot restrict access to
its content.
