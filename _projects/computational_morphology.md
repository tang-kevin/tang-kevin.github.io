---
layout: page
title: "Learning morphology: humans vs. machines"
description: "Do transformers and discriminative learners generalise irregular morphology the way speakers do?"
img: assets/img/publication_preview/KakoluRamaraoTangBaerHenney_2025_FrequencyMatters_ACL.jpg
importance: 4
category: current themes
related_publications: true
permalink: /projects/computational_morphology/
---

Irregular morphological patterns are a test case for learning: speakers often *under-learn* them and fail to extend
them to new words. We compare human generalisation with neural and non-neural models.

Earlier experimental and diachronic work showed that the Romance L-shaped morphome is under-learned by speakers
{% cite NevinsRodriguesTang_2015_Morphome_probus %}. Transformers trained on Spanish show strong frequency effects
{% cite kakoluramarao-etal-2025-frequency %} and, even when character-aware, do not generalise like humans
{% cite KakoluRamaraoTangBaerHenney_2026_character_ELRA %}. Linear Discriminative Learning provides a competitive
non-neural baseline for inflection {% cite JeongSchmitzKakoluRSteinTang_LDL_SIGMORPHON_2023 %}, and we modelled
morphological acquisition trajectories in the SIGMORPHON 2022 shared task {% cite kakolu-ramarao-etal-2022-heimorph %}.

Related work models artificial-language learning with discriminative and analogical learners
{% cite TangBaerHenney_2023_ModellingL1_LabPhon %}.

Kakolu Ramarao, A., Tang, K., & Baer-Henney, D. (2026). Transformers over-extend what humans underlearn: the case of
Spanish L-shaped morphomes. Under review. [arXiv:2507.21556](https://arxiv.org/abs/2507.21556)
