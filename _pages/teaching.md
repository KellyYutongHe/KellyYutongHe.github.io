---
layout: page
permalink: /teaching/
title: Teaching & Mentoring
description:
nav: true
nav_order: 3
---

<p class="mb-4">
  Teaching has always been a passion of mine, and my goal is to make education accessible to everyone—especially in this new era of AI. When AI tools can already solve traditional math problems and write code, I believe the heart of learning is still building: <em>"What I cannot create, I do not understand."</em> I enjoy designing open-sourced courses, experimenting with AI-native education, and sharing everything publicly so anyone around the world can learn with us.
</p>

<h2>Teaching</h2>
<div class="projects mt-3">
  <div class="container px-0">
    <div class="row row-cols-1">
      {%- for project in site.data.teaching %}
      <div class="card-item col mb-3">
        <a href="{% if project.redirect contains '://' %}{{ project.redirect }}{% else %}{{ project.redirect | relative_url }}{% endif %}">
          <div class="card hoverable" style="overflow: hidden;">
            <div class="row no-gutters align-items-stretch">
              {%- if project.img %}
              <div class="col-md-5">
                <img src="{{ project.img | relative_url }}" alt="{{ project.title }}" class="img-fluid h-100 w-100" style="object-fit: cover;">
              </div>
              <div class="col-md-7 d-flex align-items-center">
              {%- else %}
              <div class="col-md-12">
              {%- endif %}
                <div class="card-body">
                  <h3 class="card-title">{{ project.title }}</h3>
                  <p class="card-text">{{ project.description }}</p>
                </div>
              </div>
            </div>
          </div>
        </a>
      </div>
      {%- endfor %}
    </div>
  </div>
</div>

<h2 class="mt-5">Mentoring</h2>
<p>
  During my PhD, I have had the privilege of mentoring many wonderful master's and undergraduate students on research. Here are some of the students I have co-authored papers with:
</p>
<ul>
  <li><strong><a href="https://shin-woocheol.github.io/">Woocheol Shin</a></strong> — Master's @ KAIST</li>
  <li><strong><a href="https://keely-ai.github.io/">Xinyue Ai</a></strong> — Undergrad @ Peking University &rarr; Visiting Student @ CMU &rarr; PhD @ UPenn</li>
  <li><strong>Xintong Duan</strong> — Master's @ CMU &rarr; Researcher @ Morgan Stanley</li>
  <li><strong>Michail (Michael) Dontas</strong> — Master's @ CMU &rarr; ML Engineer @ Bain &amp; Company</li>
</ul>

<p class="mt-3 text-muted">
  Before my PhD, I also mentored students through Stanford AI4ALL (Computer Vision Mentor, 2021), Stanford CURIS (2021), and Stanford SURF (2020), and served as a peer advisor and tutor at the University of Rochester (2016–2019).
</p>
