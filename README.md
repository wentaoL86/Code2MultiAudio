<h1 align="center">Code2MultiAudio</h1>
<h3 align="center">A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects</h3>

<p align="center">
  Wentao Lei &nbsp; · &nbsp; Ruoshui Yang &nbsp; · &nbsp; Tianxin Xie &nbsp; · &nbsp; Li Liu<sup>*</sup><br>
  <sub>The Hong Kong University of Science and Technology (Guangzhou) &nbsp; · &nbsp; * Corresponding author</sub>
</p>

<p align="center">
  <a href="https://code2multiaudio.pages.dev/"><strong>▶ Listen to 34 edits</strong></a> &nbsp; / &nbsp;
  <a href="https://code2multiaudio.pages.dev/C2MA-arXiv.pdf">Paper</a> &nbsp; / &nbsp;
  <a href="https://github.com/wentaoL86/Code2MultiAudio">GitHub</a> &nbsp; / &nbsp;
  <a href="#citation">BibTeX</a>
</p>

**Code2MultiAudio (C2MA)** turns a natural language instruction and its source audio into an executable program. Speech, music, and sound effects share one program, so a melody extracted in one step can guide a new instrument in the next.

<p align="center">
  <a href="https://code2multiaudio.pages.dev/framework.pdf"><img src="https://code2multiaudio.pages.dev/framework.png" width="100%" alt="How C2MA generates, verifies and executes an audio editing program"></a>
</p>

## Listen to the edits

| Speech | Music | Sound effects |
| :--- | :--- | :--- |
| [“Very scared” → “totally scared”](https://code2multiaudio.pages.dev/#mmae-176) | [Humming → piano](https://code2multiaudio.pages.dev/#mmae-18) | [Underwater acoustics](https://code2multiaudio.pages.dev/#mmae-1185) |
| [Remove audience laughter](https://code2multiaudio.pages.dev/#mmae-1845) | [Piano → marimba](https://code2multiaudio.pages.dev/#mmae-513) | [Change only the second glass](https://code2multiaudio.pages.dev/#mmae-1434) |

## How it works

**Program generation.** CG-APG uses the instruction and the recording to select operations, set parameters, and connect intermediate results. The same program can edit vocal gestures, musical scores, and signal graphs.

**Program verification.** SI-APV learns from deliberate errors in audio programs. When execution fails, it ranks alternative programs against the original request.

## Results

| Benchmark | Requests | C2MA |
| :--- | ---: | :--- |
| MMAE | 2,000 | **12.00%** exact match · 86.75% consistency |
| SkyAudio-EditBench | 2,220 | **78.78%** pass rate · 1,749 passes |

<details>
<summary>Compare models and download results</summary>

### MMAE · 2,000 requests

| Model | IFR (%) | CR (%) | EMR (%) |
|:---|---:|---:|---:|
| Step-Audio-EditX | 44.86 | 58.88 | 3.05 |
| Ming-UniAudio | 29.82 | 52.71 | 3.20 |
| SkyAudio-V1 | 50.61 | 84.56 | 10.40 |
| **Code2MultiAudio** | **48.23** | **86.75** | **12.00** |

[All comparisons](https://code2multiaudio.pages.dev/data/comparisons.csv)

### SkyAudio-EditBench · 2,220 requests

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

</details>

## Citation

~~~bibtex
@misc{lei2026code2multiaudio,
  title = {{Code2MultiAudio}: A Code-Centric Paradigm for Editing Speech, Music, and Sound Effects},
  author = {Lei, Wentao and Yang, Ruoshui and Xie, Tianxin and Liu, Li},
  year = {2026},
  note = {Preprint}
}
~~~
