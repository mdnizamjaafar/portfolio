---
layout: default
title: Project stories
permalink: /projects/
project_page: true
---

<section class="project-hero">
  <p class="eyebrow">Selected work · 01—03</p>
  <h1>Small projects.<br><em>Useful thinking.</em></h1>
  <p class="project-hero-copy">A closer look at how I explore data, build practical tools, and turn a question into something people can use. The project collection on the <a href="{{ '/' | relative_url }}#work">home page</a> is still here—this page adds the context.</p>
  <a class="project-scroll" href="#case-studies">Explore the work <span aria-hidden="true">↓</span></a>
</section>

<section class="project-intro" aria-label="Project approach">
  <p class="eyebrow">How I approach a project</p>
  <div class="approach-grid">
    <article><span class="approach-number">01</span><h2>Start with a question</h2><p>Understand the task, the available information, and what a useful result should help someone do.</p></article>
    <article><span class="approach-number">02</span><h2>Make the work clear</h2><p>Use analysis, automation, or a small application to organise the work and make the process easier to follow.</p></article>
    <article><span class="approach-number">03</span><h2>Share the result</h2><p>Bring the work together in a report, workbook, presentation, or working program that can be explored.</p></article>
  </div>
</section>

<section class="case-studies" id="case-studies">
  <div class="project-section-heading">
    <div><p class="eyebrow">The portfolio</p><h2>Three ways to make<br>work more useful.</h2></div>
    <p>Each project includes links to the available source files and supporting materials. No screenshots are simulated; open the original project to see its actual deliverables.</p>
  </div>

  <article class="case-study" id="exchange-rate-automation">
    <div class="case-visual visual-code" aria-hidden="true">
      <div class="terminal-bar"><i></i><i></i><i></i><span>ex_rate_data_gov.py</span></div>
      <div class="terminal-body"><p><b>&gt;</b> Fetch daily exchange rates</p><p><b>&gt;</b> Normalise into currency-date rows</p><p class="terminal-hint">Write normalised CSV output</p><p class="terminal-cursor">_</p></div>
      <div class="visual-caption"><span>Raw API data</span><span class="caption-arrow">→</span><span>scheduled CSV</span></div>
    </div>
    <div class="case-content">
      <p class="case-meta"><span>Python</span><span>Automation</span></p>
      <h3>Automated Exchange<br>Rate Data Gov</h3>
      <p class="case-summary">A Python workflow that retrieves Malaysian exchange-rate records, reshapes them into a consistent format, and prepares them to run repeatedly with minimal manual work.</p>
      <div class="case-detail-grid">
        <div><h4>The work</h4><p>Consume the data.gov.my API, reshape the records into currency-date rows with buying, middle, and selling rates, and append new data on each run.</p></div>
        <div><h4>What it demonstrates</h4><p>API consumption, JSON processing, file handling, CSV generation, and scheduling on Windows, built without Pandas to focus on core Python skills.</p></div>
      </div>
      <div class="case-actions">
        <a class="button primary" href="https://github.com/mdnizamjaafar/python-project-automated-ex-rate-data-gov" target="_blank" rel="noopener">Explore repository <span aria-hidden="true">↗</span></a>
        <a class="text-link" href="https://github.com/mdnizamjaafar/python-project-automated-ex-rate-data-gov/blob/master/ex_rate_data_gov.py" target="_blank" rel="noopener">View Python source</a>
      </div>
    </div>
  </article>
</section>

<section class="project-note">
  <p class="eyebrow">More about my work</p>
  <h2>Interested in the bigger picture?</h2>
  <p>My experience also includes business planning, Power BI reporting, Excel automation, and Power Platform solutions.</p>
  <a class="button" href="{{ '/' | relative_url }}#experience">View experience <span aria-hidden="true">↗</span></a>
</section>
