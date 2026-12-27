<h1 align="center">Code2MultiAudio</h1>
<p align="center"><strong>A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects</strong></p>
<p align="center">Wentao Lei &nbsp;·&nbsp; Ruoshui Yang &nbsp;·&nbsp; Tianxin Xie &nbsp;·&nbsp; Li Liu<sup>*</sup><br>
The Hong Kong University of Science and Technology (Guangzhou) · HKUST(GZ)<br><sub>* Corresponding author</sub></p>
<p align="center"><a href="https://code2multiaudio.pages.dev/"><strong>Audio Demo</strong></a> · <a href="https://code2multiaudio.pages.dev/C2MA-arXiv.pdf">Preprint</a> · <a href="https://code2multiaudio.pages.dev/citation.bib">BibTeX</a></p>

[![C2MA generates, executes and verifies audio editing programs.](framework.png)](https://code2multiaudio.pages.dev/framework.pdf)

What if a violin should double the piano one octave higher? C2MA transcribes the piano once, shifts the score by 12 semitones, renders the violin, and mixes it with the original piano. Both parts share the same note timings.

## Abstract

Existing audio editing methods often leave acoustic transformations implicit or rely on predefined tool interfaces, limiting fine-grained control and compositional editing across audio domains. We introduce Code2MultiAudio (C2MA), a code-centric paradigm that unifies speech, music, and sound effect editing through executable programs. Our key insight is that code provides a common representation for expressing, composing, and verifying audio transformations. By integrating articulatory gestures, symbolic musical scores, and signal processing graphs into a shared programming framework, C2MA makes editing operations, acoustic parameters, and cross-source dependencies explicit.

We propose Compiler-Guided Audio Program Generation (CG-APG), which grounds instructions in audio scenes and synthesizes parameterized programs using structured operator constraints and compiler feedback. Our Self-Improving Audio Program Verifier (SI-APV) learns from errors introduced by perturbing executable programs. For a second training round, it selects the incorrect programs it initially scored most highly.

C2MA surpasses the reported open-weight baselines in exact match on full MMAE and in pass rate on SkyAudio-EditBench. On MMAE, it also achieves higher consistency and exact match than SkyAudio-V1. These results highlight the potential of executable code for unified audio editing.

## MMAE · 2,000

| Model | IFR (%) | CR (%) | EMR (%) |
|:---|---:|---:|---:|
| Step-Audio-EditX | 44.86 | 58.88 | 3.05 |
| Ming-UniAudio | 29.82 | 52.71 | 3.20 |
| SkyAudio-V1 | 50.61 | 84.56 | 10.40 |
| **Code2MultiAudio** | **48.23** | **86.75** | **12.00** |

[All comparisons](https://code2multiaudio.pages.dev/data/comparisons.csv)

## SkyAudio-EditBench · 2,220

| Model | IF / 5 | Preservation / 5 | Pass (%) |
|:---|---:|---:|---:|
| SAO-Instruct | 3.95 | 4.68 | 74.86 |
| Stable Audio 3 Medium | 3.72 | 4.09 | 68.92 |
| MMEdit | 3.39 | 3.82 | 62.30 |
| Ming-UniAudio-16B-A3B-Edit | 3.39 | 3.83 | 62.25 |
| AuK Base | 3.37 | 3.98 | 61.04 |
| SmartDJ | 3.26 | 3.53 | 58.69 |
| SkyAudio-V1 | 4.67 | 4.82 | 90.32 |
| **Code2MultiAudio** | **4.15** | **4.60** | **78.78** |

[Results by family](https://code2multiaudio.pages.dev/data/skyaudio.csv)

C2MA was evaluated locally. Baseline scores are published results, with SkyAudio-V1 as an API reference. Runtime configurations differ. SkyAudio-EditBench requires both scores to reach 4/5. Of 203 unchanged outputs, 130 passed.

## Citation

~~~bibtex
@misc{lei2026code2multiaudio,
  title = {{Code2MultiAudio}: A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects},
  author = {Lei, Wentao and Yang, Ruoshui and Xie, Tianxin and Liu, Li},
  year = {2026},
  note = {Preprint}
}
~~~
