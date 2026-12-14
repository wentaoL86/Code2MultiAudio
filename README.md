<h1 align="center">Code2MultiAudio</h1>
<p align="center"><strong>A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects</strong></p>

> **Play this melody on piano, then add an echo to the last phrase.**

Code2MultiAudio turns a natural language instruction into an executable program. A score preserves the melody and timing as the instrument changes. A signal graph then applies the echo to the new performance. The same framework controls speech through vocal gestures.

![Code2MultiAudio edits speech, music and sound effects through three specialized compilers.](framework.png)

## How it works

| Request | Compiler | Editable representation |
|---|---|---|
| Stress this syllable | Vocal Gesture Compiler (VGC) | Code-SPARC commands on vocal gestures and prosody |
| Play this melody on piano | Musical Score Compiler (MSC) | Code2Music note events and instrument assignment |
| Add an echo to each clap | Signal Graph Compiler (SGC) | SuperCollider delay, feedback and mixing paths |

## MMAE results

Across **2,000 development requests**, Code2MultiAudio achieves **49.29% instruction following (IFR)**, **82.35% consistency (CR)** and **10.95% exact match (EMR)**. Exact match requires every applicable criterion to pass.

Baseline scores are from [SkyAudio-V1, Tables 21 and 22](https://arxiv.org/html/2612.11830v1). Our results come from a separate evaluation run. All scores are percentages.

### Full development set · 2,000 requests

| Method | Speech EMR | Music EMR | Sound EMR | Overall IFR | Overall CR | Overall EMR |
|---|---:|---:|---:|---:|---:|---:|
| Identity (control) | 3.99 | 4.93 | 6.37 | 27.37 | 94.13 | 4.60 |
| Noise (control) | 0.00 | 0.00 | 0.00 | 32.08 | 15.68 | 0.00 |
| [Step-Audio-EditX](https://github.com/stepfun-ai/Step-Audio-EditX) | 4.69 | 1.88 | 3.07 | 44.86 | 58.88 | 3.05 |
| [Ming-UniAudio](https://github.com/inclusionAI/Ming-UniAudio) | 7.04 | 0.94 | 2.12 | 29.82 | 52.71 | 3.20 |
| **Code2MultiAudio** | **13.38** | **13.85** | **12.74** | **49.29** | **82.35** | **10.95** |

### Short inputs · 801 requests

Every input recording is at most 10 seconds long. These scores apply only to this subset.

| Method | Speech EMR | Music EMR | Sound EMR | Overall IFR | Overall CR | Overall EMR |
|---|---:|---:|---:|---:|---:|---:|
| [MMEdit](https://github.com/ty0402/MMEdit) | 0.99 | 3.94 | 4.88 | 43.12 | 47.64 | 3.50 |
| [Audio-Omni](https://github.com/ZeyueT/Audio-Omni) | 1.98 | 5.51 | 7.72 | **50.73** | 56.93 | 4.99 |
| [SmartDJ](https://github.com/penn-waves-lab/SmartDJ) (no planner) | 2.97 | 7.09 | 6.50 | 38.20 | 55.41 | 4.62 |
| [SmartDJ](https://github.com/penn-waves-lab/SmartDJ) (with planner) | 0.99 | 2.36 | 4.88 | 42.26 | 48.33 | 3.12 |
| **Code2MultiAudio** | **16.83** | **20.47** | **13.41** | 48.90 | **83.27** | **13.73** |

<details>
<summary>Results by audio domain</summary>

| Audio domains | Requests | IFR | CR | EMR | Exact matches |
|---|---:|---:|---:|---:|---:|
| Speech | 426 | 43.03 | 88.33 | 13.38 | 57 |
| Music | 426 | 53.26 | 82.80 | 13.85 | 59 |
| Sound | 424 | 53.12 | 83.78 | 12.74 | 54 |
| Music + speech | 175 | 45.09 | 82.81 | 7.43 | 13 |
| Sound + speech | 195 | 45.59 | 77.90 | 7.69 | 15 |
| Sound + music | 179 | 52.91 | 78.48 | 6.70 | 12 |
| Sound + music + speech | 175 | 50.23 | 71.71 | 5.14 | 9 |

</details>

<details>
<summary>Task complexity</summary>

| Task complexity | Requests | IFR | CR | EMR | Exact matches |
|---|---:|---:|---:|---:|---:|
| Single | 1003 | 48.67 | 87.50 | 14.26 | 143 |
| Multi-audio | 178 | 48.54 | 73.62 | 7.30 | 13 |
| Multi-hop | 200 | 45.93 | 80.86 | 6.00 | 12 |
| Multi-instruction | 226 | 48.30 | 77.05 | 2.21 | 5 |
| Multi-part | 200 | 51.28 | 79.39 | 9.00 | 18 |
| Multi-round | 193 | 55.84 | 74.42 | 14.51 | 28 |

</details>

<details>
<summary>Single operations</summary>

| Single operations | Requests | IFR | CR | EMR | Exact matches |
|---|---:|---:|---:|---:|---:|
| Global alteration | 163 | 36.16 | 93.57 | 11.66 | 19 |
| Background change | 111 | 61.23 | 87.56 | 21.62 | 24 |
| Foreground change | 163 | 41.85 | 87.80 | 8.59 | 14 |
| Local addition | 89 | 53.88 | 89.47 | 11.24 | 10 |
| Local alteration | 112 | 29.69 | 95.68 | 4.46 | 5 |
| Local extraction | 160 | 63.09 | 74.36 | 18.12 | 29 |
| Local removal | 105 | 50.98 | 87.38 | 12.38 | 13 |
| Local replacement | 100 | 57.40 | 86.79 | 29.00 | 29 |

</details>
