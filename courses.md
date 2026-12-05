---
layout: page
title: Courses
description: Explore available courses and filter by course type.
permalink: /courses/
---

Find a course that fits your next step. Choose **All**, **Free**, or **Paid** to
filter the courses.

<div class="course-filters" role="group" aria-label="Filter courses by type">
  <button type="button" class="course-filter" data-course-filter="all" aria-pressed="true">All courses</button>
  <button type="button" class="course-filter" data-course-filter="free" aria-pressed="false">Free</button>
  <button type="button" class="course-filter" data-course-filter="paid" aria-pressed="false">Paid</button>
</div>

<div id="course-list">
  {% assign courses = site.opportunities | where: "type", "course" | sort: "title" %}
  {% for course in courses %}
  <article class="course-card" data-course-card data-course-type="{{ course.price | default: 'free' | escape }}">
    {% if course.image %}
    <a class="no-hover" href="{{ course.url | relative_url }}" tabindex="-1">
      <div class="img-wrapper aspect-ratio sixteen-nine">
        {% include_cached components/hy-img.html img=course.image alt=course.title width=864 height=486 %}
      </div>
    </a>
    {% endif %}
    <p class="fine faded">{{ course.price | default: "free" | capitalize }} course{% if course.price == "paid" and course.price_display %} · {{ course.price_display | escape }}{% endif %}</p>
    <h2><a href="{{ course.url | relative_url }}" class="flip-title">{{ course.title }}</a></h2>
    {% if course.description %}<p>{{ course.description }}</p>{% endif %}
    <p><a href="{{ course.url | relative_url }}">View course details</a></p>
  </article>
  {% else %}
  <p>No courses have been added yet.</p>
  {% endfor %}
</div>

<script>
  document.querySelectorAll("[data-course-filter]").forEach((button) => {
    button.addEventListener("click", () => {
      const filter = button.dataset.courseFilter;
      document.querySelectorAll("[data-course-filter]").forEach((filterButton) => {
        filterButton.setAttribute("aria-pressed", String(filterButton === button));
      });
      document.querySelectorAll("[data-course-card]").forEach((card) => {
        card.hidden = filter !== "all" && card.dataset.courseType !== filter;
      });
    });
  });
</script>
