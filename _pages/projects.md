---
layout: page
title: Research
permalink: /research/
description: 
nav: true
nav_order: 3
display_categories: [The Distant Giants, The Local Dwarves]
horizontal: false
social: true # 
---

***How did the earliest galaxies in the Universe form? How did they assemble their stars, gas and dust, and how quickly did they evolve into the galaxies we see around us today?***

My research focuses on some of the earliest galaxies in the Universe, whose light has been travelling towards our telescopes for more than 13 billion years. Some of these galaxies appear to be surprisingly mature, despite having had so little time to evolve. This has opened up a lot of questions that myself and many other astronomers have been trying to address. 

To investigate some of these surprising galaxies, I combine observations from the James Webb Space Telescope (JWST) and the Atacama Large Millimeter/submillimeter Array (ALMA). These telescopes allow us to explore different components of distant galaxies, from their newly formed stars to their vast clouds of gas and dust. By studying the light captured by these telescopes, we can work out what these galaxies are made of, how they form stars, and how the gas within them moves, helping us piece together their evolution histories.

I also study small galaxies much closer to home. Many of these galaxies have similarities with those in the early Universe, but being much closer, we can study them in far greater detail.

Below, you can find more information about some of my recent publications.



<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-1">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
