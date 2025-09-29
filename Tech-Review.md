## Why a tech review?
A core objective of the ISSA project is the critical and technical asssesment of emerging Artificial Intelligence (AI) technologies. AI expanded at great speed in the last two of decades through a combination of greater processing power and, fundamentally, access to vast amounts of data which was for the most part mined from the internet. This rapid growth is scientifically and techncially exciting, but can also be very disorienting, especially given the influx of investment in this family of technolgoies. ISSA aims to provide orientation about emerging AI technologies in the screen sector, specifically for moving image archives in the UK. See the [townhall launch event](https://emckclac-my.sharepoint.com/:v:/r/personal/k1629337_kcl_ac_uk/Documents/Recordings/Intelligent%20Systems%20for%20Screen%20Archives%20(ISSA)%20Townhall-20250306_110137-Meeting%20Recording.mp4?csf=1&web=1&e=0V8JRx&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) for more information about aims, objectives, and timeline of the project.

In line with this objective, we drafted this tech review, which is a dedicated survey of AI tools and methods relevant in the context of Film and Television Archives. It is not meant as an exahustive list of every AI tool or method that may have an application for archives, but rather a targeted effort to assess the potential of specific tools to serve the DEERIN prototype that is an integral part of ISSA project. The guiding prinicples to select tools or methods as part of this review were as follows:

- Identify performance gaps in current models in extracting/"understanding" information from moving images relevant to screen archives or their users
- Potential standards, schemas, taxonomies, tools or methods that could be built on top of the DEERIN prototype  (rather than reproducing)
- Spotting trends about what the AI landscape is likely to offer in the medium and long term for screen archives

## Contributing
This review was conducted by [Geoffroy Noël](https://kdl.kcl.ac.uk/about/people/geoffroy-noel/) (Senior Research Software Engineer), and [Daniel Chávez Heras](https://www.kcl.ac.uk/people/daniel-chavez-heras) (Principal Investigator, ISSA), from March to September 2025 as part of the first phase of ISSA. Although the project timeline requires a cut-off point, the entries can be updated or added as needed by project partners, collaborators, sector providers and organisations. To add something to this list, please create a pull request making sure you inlcude the following:

- Title
- Link to their online home (e.g. github or arxiv), a publication (or last update) 
- Date
- Entry category (e.g. benchmark, algorithm, model, ...)
- Open/closed source

Optionally, for tools, you can list key/distinctive features; and for articles, one sentence highlighting the relevance to ISSA. Indicate if tool is not fully open source.

## Index
0. [Existing systems and technologies used by screen archives](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#0-existing-systems-and-technologies-used-by-screen-archives)
1. [Enrichment/ETL](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#1-enrichmentetl)
2. [Exploration](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#2-exploration)
3. [Retrieval](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#3-retrieval)
4. [Interaction & Generative](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#4-interaction--generative)
5. [Standards](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#5-standards)

## 0. Existing systems and technologies used by screen archives

### [Cambria File Transcoder](https://www.capellasystems.net/cambria-ftc)

> Closed Source (Proprietary) Software

features according to their website, include:
- Detect and remove black frames and color bars
- Detect score changes to help with making highlight clips
- Gauge source file complexity to optimize encoding settings
- Locate ad insertion points
- Identify registered images
- Perform Speech to Text conversion

![](images/cambria_features.png)

### [Reuters Imagen](https://imagen.io/about)

> "At Imagen, we are going beyond traditional models of AI-generated metadata such as transcription and facial recognition to truly surface the meaning behind video." 

By the sounds of it, they basically mean some kind of
  semantic search under the hood.

- partners with [WSC Sports](https://wsc-sports.com/platform/)
(proprietary): offers proprietary AI-driven platform to produce
personalised sport content
- partners with [SpeechMatics](https://www.speechmatics.com/)
(proprietary): "Enterprise-grade APIs for Speech-to-Text and Voice AI
Agents". Real-time transcription and translation.

![](https://imagen.io/hs-fs/hubfs/SJ_website_AI/AI_1.webp?width=577&height=429&name=AI_1.webp)

-----

# 1. Enrichment / ETL  
This page surveys recent research and open-source tools that support video enrichment, segmentation, and multimodal understanding.  
> ⚡ **Note:** Text in block-quotes comes from tool/method documentation or research papers.  
> 💡 **Our commentary** appears in normal paragraphs.

---

## Shot Segmentation / Shot Boundary Detection (SBD) {#shot-segmentation}
Shot segmentation—also called shot boundary detection (SBD)—divides a video into its constituent camera shots (cuts, dissolves, fades).  
Accurate SBD underpins downstream tasks such as scene detection, video summarisation, and automated editing.

- [Camera Shot Boundary Detection – task overview](https://paperswithcode.com/task/camera-shot-boundary-detection)  
- [Performance leaderboard](https://paperswithcode.com/sota/camera-shot-boundary-detection-on-clipshots)

### [AutoShot](https://github.com/wentaozhu/AutoShot) (2023)  
> *“Designed for robust detection of cuts, dissolves, and fades across diverse datasets.”*  
Open source ✔️ • MIT Licence

### [MSU Shot Boundary Detection Benchmark](https://videoprocessing.ai/benchmarks/shot-boundary-detection.html) (2020–2021)  
Benchmark site (open data set, various licences).

### [TransNetV2](https://github.com/soCzech/TransNetV2) (2020)  
> *“Lightweight deep network offering fast and accurate SBD suitable for real time or large-scale pipelines.”*  
Open source ✔️ • Apache-2.0

### [Comparison of SBD Methods](https://github.com/albanie/shot-detection-benchmarks?tab=readme-ov-file) (2016)  
Includes  
[PySceneDetect](https://github.com/Breakthrough/PySceneDetect) (2014–2024, open source ✔️ • BSD-3)  
[ffprobe/ffmpeg](https://ffmpeg.org/) (LGPL/GPL)  
[ShotDetect](https://github.com/johmathe/Shotdetect) (2012–2023, GPL-3).  

![PySceneDetect Logo](https://raw.githubusercontent.com/Breakthrough/PySceneDetect/main/website/pages/img/pyscenedetect_logo_small.png)

[⬆️ Back to top](#1-enrichmentetl)

---

## Scene Segmentation {#scene-segmentation}
Scene segmentation groups consecutive shots into semantically coherent scenes, enabling narrative-level understanding.

### [SceneRAG](https://arxiv.org/abs/2506.07600) (2025)  
> *“Retrieval-augmented generation framework that segments videos into narrative-consistent scenes using LLMs.”*  
Open source planned (check repo).

### [ShotCoL](https://www.amazon.science/blog/automatically-identifying-scene-boundaries-in-movies-and-tv-shows) (Amazon, 2021)  
Closed source ❌ • Proprietary research  
> *“Self-supervised approach that learns shot representations by pulling together neighbouring shots and pushing apart random ones.”*

![ShotCoL overview](https://assets.amazon.science/dims4/default/310fcbe/2147483647/strip/true/crop/1921x1081+0+0/resize/1200x675!/format/webp/quality/90/?url=http%3A%2F%2Famazon-topics-brightspot.s3.amazonaws.com%2Fscience%2F9a%2F25%2Faceb07704f37bc0ee6ba2cc7d5c7%2Famazonscience-queryshotdiagram-marvelousmrsmaisel-jul22-v2.jpg)

[⬆️ Back to top](#1-enrichmentetl)

---

## Visual Embeddings {#visual-embeddings}
Multimodal embedding models map images, video frames, and text into a shared representation space for cross-modal search and retrieval.

### [VLM2Vec-V2](https://tiger-ai-lab.github.io/VLM2Vec/) (2025)  
> *“Encodes images of any resolution and text of any length, supporting instruction-guided retrieval.”*  
Open source ✔️ • MIT Licence  

![VLM2Vec teaser](https://tiger-ai-lab.github.io/VLM2Vec/static/images/teaser.png)

[⬆️ Back to top](#1-enrichmentetl)

---

## Visual Question Answering (VQA) {#vqa}
Visual Question Answering combines image/video understanding with natural-language reasoning to answer free-form questions.  
- [Latest VQA papers and code](https://paperswithcode.com/task/visual-question-answering/latest)

[⬆️ Back to top](#1-enrichmentetl)

---

## Cinematic Feature Classification {#cinematic}
Beyond detecting shots and scenes, researchers are training models to recognise cinematographic properties such as camera angle, framing, lighting, and lens choice.

### [ShotBench / ShotVL](https://vchitect.github.io/ShotBench-project/) (2025)  
> *“Benchmark and specialist model for expert-level cinematic understanding covering shot size, framing, camera angle, lens type, lighting condition, composition, and camera movement.”*  
Open source ✔️ • Apache-2.0  

![ShotBench cinematic features](https://vchitect.github.io/ShotBench-project/assets/images/overview/figure1.jpg)

[⬆️ Back to top](#1-enrichmentetl)

---

## Video Understanding {#video-understanding}
Video understanding models integrate temporal, visual, and sometimes audio/text information to analyse long, complex streams.

- [Latest papers and code](https://paperswithcode.com/task/video-understanding/latest)

Examples (licence status varies—check individual repos):  
* [Flash-VStream](https://zhang9302002.github.io/vstream-iccv-page/) (2025) – open source ✔️  
* [Video-STaR](https://github.com/orrzohar/Video-STaR) (2024) – open source ✔️  
* [VideoAgent](https://wxh1996.github.io/VideoAgent-Website/) (2024) – open source ✔️  
* [Shot2Story](https://github.com/bytedance/Shot2Story/tree/master/code) (2023– ) – open source ✔️  
* [Eagle 2.5](https://github.com/NVlabs/EAGLE) (2025) – open source ✔️  
* [Twelve Labs](https://www.twelvelabs.io/) – commercial platform ❌ (closed).

[⬆️ Back to top](#1-enrichmentetl)

---

## Audio Description {#audio-description}
Audio Description (AD) provides narrated commentary to make visual content accessible.

### [DANTE-AD](https://andrewjohngilbert.github.io/DANTE-AD/) (2025)  
> *“Dual-vision Transformer fusing frame and scene embeddings for context-aware AD over long sequences.”*  
Open source ✔️ • MIT Licence

### [AutoAD III](https://www.robots.ox.ac.uk/~vgg/research/autoad/) (2024)  
> *“Constructs aligned video/AD datasets and introduces new evaluation metrics.”*  
Open source ✔️ • GPL-3

[⬆️ Back to top](#1-enrichmentetl)

---

## Subtitling {#subtitling}
Automatic subtitling generates speaker-aware transcripts of dialogue with precise timing and character identification.

### [Look, Listen and Recognise](https://www.robots.ox.ac.uk/~vgg/research/look-listen-recognise/) (2023)  
Open source ✔️ • GPL-3  
> *“Character-aware audio-visual method creating full transcripts with time-aligned speech segments and speaker labels.”*

[⬆️ Back to top](#1-enrichmentetl)

---

## Speaker Detection {#speaker-detection}
Identifying the active speaker is vital for accurate subtitling and dialogue analysis.

### [GestSync](https://www.robots.ox.ac.uk/~vgg/research/gestsync/)  
Open source ✔️ • GPL-3  
> *“Determines whether a person’s gestures are correlated with their speech, enabling speaker detection without visible faces.”*  
[Demo on HuggingFace](https://huggingface.co/spaces/sindhuhegde/gestsync)

[⬆️ Back to top](#1-enrichmentetl)

---

## Summary
These tools illustrate rapid advances in video segmentation, multimodal embedding, and content understanding.  
From low-level shot detection to high-level cinematic analysis and cross-modal retrieval, they form a rich ecosystem to support archival enrichment, intelligent search, and innovative user experiences in moving-image collections.

[⬆️ Back to top](#1-enrichmentetl)

-----

## 2. Exploration
## 3. Retrieval
## 4. Interaction & Generative
## 5. Standards