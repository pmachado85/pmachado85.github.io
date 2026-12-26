---
layout: page
permalink: /publications/
title: publications
description: Papers in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Light theme only: gray text slightly darker than the theme default -->
<style>
  html:not([data-theme="dark"]) .publications h2.bibliography { color: rgba(0, 0, 0, 0.3); }
  html:not([data-theme="dark"]) .publications ol.bibliography li .author > span.more-authors:not(:hover) { color: #666; border-bottom-color: #666; }
</style>

The full citation record is on [INSPIRE](https://inspirehep.net/authors/1068045).

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
