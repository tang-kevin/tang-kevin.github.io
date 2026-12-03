---
layout: page
permalink: /code/
title: code & data
description: Corpora, toolkits and code released by me and the SLaM Lab. Paper-specific data and analysis scripts are linked from each entry on the <a href="/publications/">publications</a> page.
nav: true
nav_order: 3
---

## Corpora and datasets

**SEAR: Slips of the EAR corpus.** About 5,000 naturally occurring misperceptions of conversational English in a standardised format, compiled for my PhD. [searproject.org](https://www.searproject.org)

**SUBTLEX-PT-BR.** A 61-million-word corpus of conversational Brazilian Portuguese compiled from film subtitles; unigram frequencies on [OSF](https://osf.io/vb5yp/). Cite: Tang, K. (2012). _A 61 million word corpus of Brazilian Portuguese film subtitles as a resource for linguistic research._ UCL Working Papers in Linguistics 24, 208–214. [pdf](/Files/publications/Tang_2012_SUBTLEXPTBR_UCLWPL2.pdf) · [bib](/Files/publications/Tang_2012_SUBTLEXPTBR_UCLWPL2.bib) · License: CC BY-NC-ND 4.0

**ParsText.** A digraphic Tajik–Farsi corpus for transliteration ([paper](https://aclanthology.org/2024.cawl-1.1), [data](https://doi.org/10.17605/OSF.IO/37GZX)).

**Heine Speech Corpus (HSC) development resources.** Reading material, a language-history questionnaire and a SpeechRecorder implementation for studying speech rhythm, tempo and information rate across 10 languages and proficiency levels. [osf.io/hnpjk](https://osf.io/hnpjk)

**SUBTLEX-KR.** A 90-million-word subtitle corpus of conversational Korean (Tang & de Chene, LabPhon 14, [poster](/Files/Slides/Tang_deChene_LabPhon14_v4.1.Final.pdf)). Please [email me](mailto:kevin.tang@hhu.de) if you would like to be notified when it is released.

## Toolkits

**Praat Toolkit.** A collection of Praat scripts for specific purposes; see the wiki on OSF. [osf.io/8qaxp](https://osf.io/8qaxp/)

**Linger Toolkit.** Python/R scripts that replace Linger's outdated analysis tools (Lingalyzer, Lingrapher, Subjector) for reading and listening experiments. [osf.io/v59gr](https://osf.io/v59gr/)

## Teaching resources

- [Python for Linguists](https://osf.io/mqzuj): student-led projects
- [Vocal Alchemy: Shaping Voices with Signal Processing](https://osf.io/r8967): student projects from an interdisciplinary course with neurology and music
- [Interactive web-based review units for phonetics and phonology](https://doi.org/10.17605/OSF.IO/KJNAD)
- [FOSStering Digital Humanities through Accent Diversity & Conversational Devices](https://osf.io/2cg9z/)

Questions or suggestions about any of these: [kevin.tang@hhu.de](mailto:kevin.tang@hhu.de).

{% if site.data.repositories.github_users %}

## SLaM Lab on GitHub

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>
{% endif %}

{% if site.data.repositories.github_repos %}

## Code from recent papers

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
