---
layout: page
permalink: /publications/
title: publications
description: Journal articles, conference proceedings, book chapters and other outputs, newest first.
nav: true
nav_order: 2
---

Wherever possible, data and analysis scripts are shared via the **Code** button. For the complete record, including talks and posters, see my [CV](/cv/).


<!-- _pages/publications.md -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">preprints &amp; under review</h2>

{% bibliography --file preprints --group_by none %}

<h2 class="bibliography">published</h2>

{% bibliography --file papers %}

</div>

