---
layout: page
title: "Fair language technology"
description: "Speech and language technology that works for every speaker: dialect bias in ASR and NLP, and tools for under-resourced languages and scripts."
img: assets/img/publication_preview/MojaradTang_2026_Probing_Interspeech.jpg
importance: 2
category: current themes
related_publications: true
permalink: /projects/fair_language_tech/
---

**English focus:** dialect bias in speech recognition and NLP for African American English and Newcastle English.

Speech and language technology works best for the dialects, languages and scripts it was trained on. My group studies
where and why systems fail for under-represented speakers, and builds openly released resources to close the gap.

### Dialect bias in speech recognition

ASR systems systematically mis-transcribe features of African American English such as habitual *be*
{% cite Martin_Tang_RacialBias_HabBe_Interspeech2020_2020 %}. We have analysed lexical and contextual sources of these
errors {% cite MojaradTang_2025_ASRAAE_Interspeech %} and probed which layers of wav2vec 2.0 and Whisper encode
consonant-cluster reduction {% cite MojaradTang_2026_Probing_Interspeech %}. A parallel line of work examines Newcastle
English {% cite SerditovaTangSteffens_2025_ASRNewcastle_Interspeech SerditovaTang_2026_ASRNewcastle_SpeechComm %}.

### NLP for African American English

Disambiguating morphosyntactic features such as habitual *be*
{% cite Harrison_Martin_Moeller_Tang_Disambig_Hab_be_2022 previlon-etal-2024-leveraging-syntactic %}, and evaluating
LLMs as grammatical-feature taggers {% cite porwal-etal-2025-analysis %}. The NEH-funded project *Reanimating African
American Oral Histories of the Gulf South* turned oral-history archives into a linguistic corpus
{% cite MoellerDavisPrevilonBottiniTang_RiCL_2024 SimmonsHamiltonTangMoeller_2025_MeetingTwoWorlds_OHR %}.

### NLP for low-resource languages

- **Tajik–Farsi transliteration:** Tajik and Farsi are close varieties written in different scripts. The ParsText
  digraphic corpus {% cite merchant-tang-2024-parstext %} and the ParsTranslit model
  {% cite MerchantTang_2026_ParsTranslit_EACL %} ([code](https://github.com/merchantrayyan/ParsTranslit/)) connect
  the two. See also Merchant, Kakolu Ramarao & Tang, _Connecting the Persian-speaking world through transliteration_,
  in Advances in Iranian Linguistics III, John Benjamins (accepted; [arXiv:2502.20047](https://arxiv.org/abs/2502.20047)).
- **Forced alignment for under-resourced speech:** bootstrapping forced-alignment tools for closely related Mayan
  languages {% cite TangBennett_2019_BootstrappingForcedAlignment_ICPhS %}, and diagnosing and evaluating alignment
  errors in code-mixed Hindi–English speech
  {% cite Pandey_Gogoi_Tang_FA_CodeMixed_CSWorkshop2020 PandeyGogoiTang_2026_ForcedAlign_Interspeech %}.
- **Persian discourse classification:** Sorahi, S., Tang, K., & Kazemian, R. (2026). The impact of synthetic data
  augmentation on discourse-pragmatic function classification. Under review. [arXiv:2609.03652](https://arxiv.org/abs/2609.03652)

### NLP for the public interest

A computational linguistic analysis of the lyrics of the German band Frei.Wild {% cite schneeberger-tang-2026-right %}.

### Health communication

Making culturally tailored cancer-prevention interventions linguistically responsive to speakers of different Englishes
{% cite Davisetal_fromEnglishtoEnglishes_JMIR_2024 %}.
