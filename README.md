<h1 align="center">Code2MultiAudio</h1>
<h3 align="center">A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects</h3>

<p align="center">
  Wentao Lei &nbsp; · &nbsp; Ruoshui Yang &nbsp; · &nbsp; Tianxin Xie &nbsp; · &nbsp; Li Liu<sup>*</sup><br>
  <sub>The Hong Kong University of Science and Technology (Guangzhou) &nbsp; · &nbsp; * Corresponding author</sub>
</p>

<p align="center">
  <a href="https://code2multiaudio.pages.dev/"><strong>🎧&nbsp;Demo Page</strong></a> &nbsp; &nbsp;
  <a href="https://code2multiaudio.pages.dev/C2MA-arXiv.pdf"><strong>📄&nbsp;Paper</strong></a> &nbsp; &nbsp;
  <a href="https://github.com/wentaoL86/Code2MultiAudio"><strong>🐙&nbsp;GitHub</strong></a> &nbsp; &nbsp;
  <a href="https://code2multiaudio.pages.dev/citation.bib"><strong>📚&nbsp;BibTeX</strong></a>
</p>

**Code2MultiAudio (C2MA)** turns a natural language instruction and its source audio into an executable program. Speech, music, and sound effects share one program, so a melody extracted in one step can guide a new instrument in the next.

<p align="center">
  <a href="https://code2multiaudio.pages.dev/framework.pdf"><img src="https://code2multiaudio.pages.dev/framework.png" width="100%" alt="How C2MA generates, verifies and executes an audio editing program"></a>
</p>

## Overall Results

### MMAE · 2,000 requests

| Model | Instruction following (%) ↑ | Consistency (%) ↑ | Exact match (%) ↑ |
|:---|---:|---:|---:|
| Step-Audio-EditX | 44.86 | 58.88 | 3.05 |
| Ming-UniAudio | 29.82 | 52.71 | 3.20 |
| SkyAudio-V1 (API) | 50.61 | 84.56 | 10.40 |
| **Code2MultiAudio** | **48.23** | **86.75** | **12.00** |

### SkyAudio-EditBench · 2,220 requests

| Model | Instruction following / 5 ↑ | Preservation / 5 ↑ | Pass rate (%) ↑ |
|:---|---:|---:|---:|
| SAO-Instruct | 3.95 | 4.68 | 74.86 |
| Stable Audio 3 Medium | 3.72 | 4.09 | 68.92 |
| MMEdit | 3.39 | 3.82 | 62.30 |
| Ming-UniAudio-16B-A3B-Edit | 3.39 | 3.83 | 62.25 |
| AuK Base | 3.37 | 3.98 | 61.04 |
| SmartDJ | 3.26 | 3.53 | 58.69 |
| SkyAudio-V1 (API) | 4.67 | 4.82 | 90.32 |
| **Code2MultiAudio** | **4.15** | **4.60** | **78.78** |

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
