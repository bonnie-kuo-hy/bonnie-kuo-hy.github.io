---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* M.S. in Computer Science and Information Engineering, National Taiwan University, 2026 – present (advisor: Prof. Shih-Wei Li)

Research Experience
======
* 2026 – Present: M.S. Student Researcher, System Security Lab (SSLab), National Taiwan University
  * Research topic: agentic system security, studying and defending against the security risks of AI agent systems
  * Advisor: Prof. Shih-Wei Li

Teaching
======
* Fall 2026: Teaching Assistant, Systems Programming (SP), CSIE, National Taiwan University

{% if site.publications.size > 0 %}
Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endif %}
