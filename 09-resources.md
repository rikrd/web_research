---
layout: page
title: Resources
permalink: /resources/
---

## Datasets

### Synth-DoPaCo <span class="tag tag-new">New</span>
[<img class="fig-right" src="{{ site.baseurl }}/assets/synth-dopaco.png" alt="Synth-DoPaCo audio generation pipeline: text-to-speech with persona-conditioned voices, sound events and room acoustics">](https://doi.org/10.21437/Interspeech.2026-2901)
Synthetic doctor–patient conversations for long-form audio summarisation, generated with the [SDialog toolkit](https://doi.org/10.18653/v1/2026.eacl-demo.23) ([Interspeech 2026 paper](https://doi.org/10.21437/Interspeech.2026-2901)). → [Hugging Face](https://huggingface.co/datasets/Play-Your-Part/Synth-DoPaCo)

### TABMON detections <span class="tag tag-new">New</span>
[<img class="fig-right" src="{{ site.baseurl }}/assets/tabmon-pipeline.png" alt="TABMON data pipeline: audio segments from the sensor bucket processed by BirdNet + MLP, sampled for expert annotation and model validation and refinement">](https://doi.org/10.1111/2041-210X.70308)
Bird detections and expert annotations from the [TABMON](https://www.nina.no/english/TABMON) transnational European passive acoustic monitoring network ([paper](https://doi.org/10.1111/2041-210X.70308)). → [Zenodo](https://doi.org/10.5281/zenodo.17511367)

### Eiffel Tower: A Deep-Sea Underwater Dataset for Long-Term Visual Localization
[<img class="fig-right" src="{{ site.baseurl }}/assets/eiffel_tower_topology.jpg" alt="Eiffel Tower hydrothermal vent site topology">](https://sextant.ifremer.fr/record/seanoe:92226/)

[Eiffel Tower](https://sextant.ifremer.fr/record/seanoe:92226/) is a new deep-sea dataset to benchmark underwater long-term visual localization. The dataset is composed of images from four visits to the same hydrothermal vent edifice over the course of five years. Camera poses and a common geometry of the scene were estimated using navigation data and Structure-from-Motion. This serves as a reference when evaluating visual localization techniques. An analysis of the data provides insights about the major changes observed throughout the years. We have evaluated several well-established visual localization methods on the dataset, showing there is still room for improvement in underwater long-term visual localization.

### ScribbleLens: Dutch Historical Handwritten Documents
[<img class="fig-right" src="{{ site.baseurl }}/assets/scribblelens.jpg" alt="Example page from the ScribbleLens corpus">](https://openslr.org/84/)

[ScribbleLens](https://openslr.org/84/) is a new handwritten corpus based on 400-year-old, cursive, early modern Dutch documents such as ship journals and daily logbooks. The 1000 page collection has been segmented into lines and we provide textual transcriptions on 20% of the pages. Other annotations such as handwriting slant, year of origin, complexity, and writer identity have been manually added. With over 80 writers this corpus is significantly larger and more varied than other existing data sets such as Spanish RODRIGO. We provide train/test splits, experimental results from an automatic transcription baseline and tools to facilitate its use in deep learning research. The manuscripts span over 150 years of significant journeys by captains and traders from the Vereenigde Oost-indische Company (VOC) such as Tasman, Brouwer and Van Neck, making this resource also valuable to historians and the paleography community.

### Audio-visual Lombard speech
[<img class="fig-right" src="{{ site.baseurl }}/assets/avlombardgrid.png" alt="Sample frames from the Audio-Visual Lombard Grid corpus">](http://spandh.dcs.shef.ac.uk/avlombard/)

[The audio-visual Lombard Grid speech corpus](http://spandh.dcs.shef.ac.uk/avlombard/) is a bi-view audiovisual Lombard speech corpus which can be used to support joint computational-behavioral studies in speech perception. The corpus includes 54 talkers, with 100 utterances per talker (50 Lombard and 50 plain utterances). This dataset follows the same sentence format as the audiovisual Grid corpus, and can thus be considered as an extension of that corpus. The sentence sets used in the Lombard Grid corpus are unique, however, and have not been utilized by the Grid corpus.

### Consistent confusions
[<img class="fig-right" style="filter: invert(100%);" src="{{ site.baseurl }}/assets/consistent_confusion.png" alt="English Consistent Confusion Corpus logo">](http://spandh.dcs.shef.ac.uk/ECCC/)

[The English Consistent Confusion Corpus](http://spandh.dcs.shef.ac.uk/ECCC/) is a large-scale collection of noise induced British English speech misperceptions. These misperceptions have been elicited by asking listeners to transcribe English words mixed with complex noise backgrounds.

### CHiME Corpus
[The CHiME corpus](https://catalog.ldc.upenn.edu/LDC2017S24) (LDC2017S24) — multi-channel recordings of speech in everyday noisy environments, collected for the [CHiME challenges](http://spandh.dcs.shef.ac.uk/chime_challenge/) on speech separation and recognition.

## Software

### sDialog <span class="tag tag-new">New</span>
[<img class="fig-right" src="{{ site.baseurl }}/assets/sdialog.png" alt="SDialog architecture overview: auxiliary, core and output modules over a generative LLM backbone">](https://doi.org/10.18653/v1/2026.eacl-demo.23)

[sDialog](https://github.com/idiap/sdialog) is a Python toolkit for end-to-end work with LLM-based conversational agents: agent building, user simulation, dialog generation and evaluation ([EACL 2026 demo](https://doi.org/10.18653/v1/2026.eacl-demo.23)).

### DistSup
[DistSup](https://github.com/distsup/DistSup) is a library to facilitate research in weakly supervised (distantly supervised) learning on sequential data.

### Loudia
[<img class="fig-right" src="{{ site.baseurl }}/assets/loudia.png" alt="Loudia signal flow diagram">](https://github.com/rikrd/loudia)

Loudia is a Free Software audio processing library written in C++. It implements a variety of common processing blocks such as Windowing, FFT/IFFT, FIR/IIR Filters, onset detectors, pitch estimation, MFCC, LPC, NMF.

 - [Loudia](https://github.com/rikrd/loudia) (GNU/GPL v3 or later)

### Geomerative
[<img class="fig-right" src="{{ site.baseurl }}/assets/geomerative.jpg" alt="Generative artwork made with Geomerative">](https://github.com/rikrd/geomerative)

Geomerative is a library for Processing. It extends 2D geometry operations to facilitate generative geometry. Includes a TrueType font and an SVG interpreters. This library exposes the shapes (such as vector drawings or typographies) in a more approchable way. Geomerative simplifies access to the paths, the handles and the points, making it easy to develop generative typography and geometry pieces in Processing.

 - [Geomerative](https://github.com/rikrd/geomerative) for Processing (Java)

### Fisica

[<img class="fig-right" src="{{ site.baseurl }}/assets/fisica.png" alt="Fisica 2D physics demo">](https://github.com/rikrd/fisica)

Fisica is a wrapper around the 2D physics simulation library JBox2D. It tries to make it much easier to create physical models by exposing an object oriented API similar to PPhys2D physics library for Processing. This library was designed mainly for educational purposes.

 - [Fisica](https://github.com/rikrd/fisica) for Processing (Java)
