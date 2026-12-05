# Portfolio content

The homepage lists documents in `_opportunities/`. Add one Markdown file per
course, video, book, or other opportunity. The document title, image, and
description appear in the list; its body becomes the detail page.

Example front matter:

```yaml
---
title: Example course
description: A short introduction to the course.
type: course
price: free
image: /assets/img/example-course.jpg
signup_form_embed: https://docs.google.com/forms/d/e/FORM_ID/viewform?embedded=true
---

Add the full description and any details people need before signing up.
```

For a video, set `type: video` and `youtube_id` to the YouTube video ID. It will
be embedded on the detail page. Add `signup_form_embed` too if you want to
collect email addresses for that video.

Create each Google Form, set it to collect email addresses, and copy its
embedded URL into `signup_form_embed`. Set the form's confirmation message to
include the next-step link: a course or download link for a free resource, or
a payment link for a paid one. Google Forms shows this message after submission;
it does not automatically redirect to a custom URL.

For paid resources, configure the payment provider to send successful
customers to the course, community, or download. Do not put private course or
download URLs in this repository: GitHub Pages is static, so published page
source and links cannot be protected by an email form. Use the payment or
course provider to control access after payment.
