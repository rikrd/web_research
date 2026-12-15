---
layout: post
title: "A Busy End to 2026: LF²AR, SepRQ, and Listening to Birds at Continental Scale"
description: "New papers at COLM, EMNLP-lineage speech LMs, JASA and Methods in Ecology and Evolution"
permalink: /papers-2026-roundup/
---

Quick catch-up on what has landed since the last post — the full list is refreshed on the [publications page](/publications/).

**Speech & multimodal language models**

- 🐦 **LF²AR** — *Accounting for Layerwise Dynamics to Improve Multimodal Adaptation of Language Models* (Cuervo, Moumen, Labrak, Khurana, Laurent, Rouvier, Woodland, **Marxer**), **COLM 2026**. Transformers first abstract, then refine — and that layerwise dynamic is what should drive how we bolt a perceptual modality onto a text-pretrained LM. [HAL](https://hal.science/hal-05857021) · [arXiv](https://arxiv.org/abs/2503.06211)
- 🌍 **Shared Circuits for Shared Grammar** (Gidi, Almudévar, Park, Saphra, **Marxer**), also **COLM 2026** — mechanistic interpretability across 29 languages: multilingual LLMs route subject-verb agreement through largely shared attention heads, with cross-lingual similarity tracking how overtly a language marks agreement. [arXiv](https://arxiv.org/abs/2608.18545)
- **SepRQ** (Baroudi, Bredin, **Marxer**), preprint — self-supervised pre-training on *mixtures* via a mask-free, multi-scale pseudo-separation objective over frozen random-projection codebooks; strong SUPERB diarization/separation results with ~86M inference parameters. [HAL](https://hal.science/hal-05886754) · [arXiv](https://arxiv.org/abs/2610.04690) · [project](https://sevkod.github.io/SepRQ/)
- **Steering Speech-Language Models** (Baroudi et al. with Ravanelli, Bredin, **Marxer**) — training-free task specialisation via contrastive activation addition. [HAL](https://hal.science/hal-05886760)
- **Discrete Audio Tokens: More Than a Survey!** (Mousavi et al., ~20 labs incl. Watanabe, Ravanelli, **Marxer**), **TMLR 2025** — the field-wide tokenizer benchmark. [HAL](https://hal.science/hal-05424376)

**Bioacoustics & machine listening**

- 🎙️ **TABMON** (Cretois, Rosten, …, Glotin, **Marxer**, Stowell, et al.), **Methods in Ecology and Evolution 2026** — design and deployment of a standardised transnational passive acoustic monitoring network: 108 autonomous sensors across Norway, the Netherlands, France and Spain along a continental bird-migration route, with a shared ML pipeline. [HAL](https://hal.science/hal-05645817) · [DOI](https://doi.org/10.1111/2041-210X.70308)
- **Data-driven sampling strategies for fine-tuning bird detection models** (Bernard, McEwen, Cretois, Glotin, Stowell, **Marxer**), **JASA 159, 2026** — how to spend a scarce annotation budget when adapting BirdNET-class detectors to local deployment conditions. [HAL](https://hal.science/hal-05645784) · [DOI](https://doi.org/10.1121/10.0043947)
- **Spatial validation of acoustic individual identification without ground truths** (Best et al., incl. **Marxer**), **PeerJ 2026** — a case study on Cao-Vit gibbons. [HAL](https://hal.science/hal-05533845)
