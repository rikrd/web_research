---
layout: post
title: "JSALT 2025 'Play Your Part': How One Summer Team Turned Into Toolkits, Datasets and a Challenge"
description: "SDialog, Synth-DoPaCo / BeTraC 2026, a COLM 2026 interpretability study and EmoPilot — the outcomes of the team I led at the Jelinek Summer Workshop, all now published"
permalink: /jsalt-2025-play-your-part/
---

Last summer I led the **Play Your Part** team at [JSALT 2025](https://jsalt2025.fit.vut.cz/play-your-part), the Jelinek Memorial Summer Workshop on Speech and Language Technology — the 32nd edition of the legendary CLSP (Johns Hopkins) workshop, this time hosted at Brno University of Technology with Phonexia, June 23 – August 1. Twenty-five researchers and students from Idiap, Ohio State, TU Darmstadt, University of Zurich, Stenograf, JHU and LIS spent six weeks on a single question: **can LLM agents stick to their role in long-form interactions** — how do we measure deviations, and how do we control them? Our testbeds were multi-turn task-oriented dialogue and, on the audio side, simulated doctor–patient consultations.

A year and a half later, everything that came out of that summer is now in the open:

**Software**

- 🧰 **SDialog** — *A Python Toolkit for End-to-End Agent Building, User Simulation, Dialog Generation, and Evaluation* (Burdisso, Baroudi, Labrak, Grünert, Cyrta, Chen, Madikeri, Villatoro-Tello, **Marxer**, Motlicek), **EACL 2026 System Demonstrations**. The full pipeline we built to close the loop between simulating a conversational agent, generating dialogs, and evaluating them — open-sourced at [github.com/idiap/sdialog](https://github.com/idiap/sdialog). [Paper DOI](https://doi.org/10.18653/v1/2026.eacl-demo.23)

**Data**

- 🩺 **Synth-DoPaCo** — *Generating Synthetic Doctor-Patient Conversations for Long-form Audio Summarization* (Labrak, Grünert, Baroudi, Chun, Cyrta, Burdisso, Hassoon, Liu, Rothschild, Van Deusen, Motlicek, Perrault, **Marxer**, Schaaf), **Interspeech 2026**. 8,800 synthetic first-visit consultations (~1,300 h of audio) with transcripts and SOAP notes: persona-driven LLM dialogues rendered by multi-speaker TTS with overlaps, room acoustics and sound events, plus LLM-written reference notes — built entirely from open-weight models, released [CC-BY-4.0 on Hugging Face](https://huggingface.co/datasets/Play-Your-Part/Synth-DoPaCo). [Paper DOI](https://doi.org/10.21437/Interspeech.2026-2901)

**Challenge**

- 🏁 **BeTraC 2026** — Synth-DoPaCo became the training data for the [Beyond Transcription Challenge](https://betrac.github.io/): generate clinical SOAP notes *directly from audio*, with no intermediate transcription allowed, in lightweight (≤6B) and heavyweight (≤36B) tracks. Results — including evaluation on real recorded OSCE consultations — were reported in the [challenge overview paper](https://arxiv.org/abs/2611.39970) (Chun, Cornell, Hassoon, Garcia-Perera, Müller, Schaaf, Perrault, Nov 2026).

**Models & methods**

- 🌐 **Shared Circuits for Shared Grammar** — *Tracing Subject-Verb Agreement Across Languages* (Gidi, Almudévar, Park, Saphra, **Marxer**), **COLM 2026**. The mechanistic-interpretability thread of the summer paid off: multilingual LLMs route subject–verb agreement through largely shared attention heads across 29 languages, and cross-lingual similarity tracks how overtly a language marks agreement — with our team's undergraduate Isabella Gidi leading and Antonio Almudévar aboard. [arXiv](https://arxiv.org/abs/2608.18545)
- 🎭 **EmoPilot** — *Label-Free Emotion Cue Prediction for Zero-Shot Text-to-Speech* (Chen, Xu, Farhadipour, Burdisso, Cyrta, Dellwo, Madikeri, **Marxer**, Motlicek), **IEEE SLT 2026** (presented this month). Instead of mapping text to emotion labels, it predicts the TTS backend's own emotion embedding directly from the text — reaching near ground-truth-prompt quality on MSP-Podcast without any emotion annotation. [arXiv](https://arxiv.org/abs/2612.05671)
- Several threads are still growing: healthcare-oriented diarization-aware ASR on the DoPaCo line ([DASHA](https://arxiv.org/abs/2603.06373) is in the pipeline), and my PhD students [Séverin Baroudi](/supervision/) and Yanis Labrak extended the summer's work into [steering speech-language models](https://hal.science/hal-05886760) at Idiap.

The workshop model still works its magic: six weeks, one whiteboard, a mixed crew of mechanistic-interpretability people, dialogue-systems people, speech people and clinical NLP people — and you leave with more collaborations than papers. All JSALT 2025 team presentations are on [YouTube](https://youtube.com/playlist?list=PLSeS0sl8xpTwz7h5iJSniiF89iUdZXNJ2).
