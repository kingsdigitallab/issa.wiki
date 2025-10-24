## Why a tech review?
A core objective of the ISSA project is the critical and technical asssesment of emerging Artificial Intelligence (AI) technologies. AI expanded at great speed in the last two of decades through a combination of greater processing power and, fundamentally, access to vast amounts of data which was for the most part mined from the internet. This rapid growth is scientifically and techncially exciting, but can also be very disorienting, especially given the influx of investment in this family of technolgoies. ISSA aims to provide orientation about emerging AI technologies in the screen sector, specifically for moving image archives in the UK. See the [townhall launch event](https://emckclac-my.sharepoint.com/:v:/r/personal/k1629337_kcl_ac_uk/Documents/Recordings/Intelligent%20Systems%20for%20Screen%20Archives%20(ISSA)%20Townhall-20250306_110137-Meeting%20Recording.mp4?csf=1&web=1&e=0V8JRx&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) for more information about aims, objectives, and timeline of the project.

In line with this objective, we drafted this tech review, which is a dedicated survey of AI tools and methods relevant in the context of Film and Television Archives. It is not meant as an exahustive list of every AI tool or method that may have an application for archives, but rather a targeted effort to assess the potential of specific tools to serve the [DEERIN Prototype](https://slides.movingpixel.net/rendered/ISSA-BFI-2025/#/9) that is an integral part of ISSA project. The guiding prinicples to select tools or methods as part of this review were as follows:

- Identify performance gaps in current models in extracting/"understanding" information from moving images relevant to screen archives or their users
- Potential standards, schemas, taxonomies, tools or methods that could be built on top of the DEERIN prototype  (rather than reproducing)
- Spotting trends about what the AI landscape is likely to offer in the medium and long term for screen archives

-----

## Contributing
This review was conducted by [Geoffroy Noël](https://kdl.kcl.ac.uk/about/people/geoffroy-noel/) (Senior Research Software Engineer), and [Daniel Chávez Heras](https://www.kcl.ac.uk/people/daniel-chavez-heras) (Principal Investigator, ISSA), from March to September 2025 as part of the first phase of ISSA. The presentation for the Wiki was assembled by [Kirsty Warner](https://warwick.ac.uk/fac/soc/pais/people/warner/). Although the project timeline requires a cut-off point, the entries can be updated or added as needed by project partners, collaborators, sector providers and organisations. To add something to this list, please create a pull request making sure you include the following:

- Title
- Link to their online home (e.g. GitHub or arXiv), a publication (or last update) 
- Date
- Entry category (e.g. benchmark, algorithm, model, ...)
- Open/closed source

Optionally, for tools, you can list key/distinctive features; and for articles, one sentence highlighting the relevance to ISSA. Indicate if the tool is not fully open source.

⚡ Quoted text is taken from papers, repositories, or tool documentation.  
💡 Plain text is our own (ISSA) commentary.

-----

## Index
0. [Existing systems and technologies used by screen archives](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#0-existing-systems-and-technologies-used-by-screen-archives)
1. [Enrichment/ETL](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#1-enrichmentetl)
2. [Exploration](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#2-exploration)
3. [Retrieval](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#3-retrieval)
4. [Interaction & Generative](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#4-interaction--generative)
5. [Standards](https://github.com/kingsdigitallab/issa/wiki/Tech-Review#5-standards)

-----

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

## 1. Enrichment / ETL

This page surveys recent research and open-source tools supporting video enrichment, segmentation, and multimodal understanding.

- [Trending research on Hugging Face](https://huggingface.co/papers/trending?q=ETL)  

---

## Shot Segmentation / Shot Boundary Detection (SBD) {#shot-segmentation}
Shot segmentation—also called shot boundary detection—divides a video into its constituent camera shots (cuts, dissolves, fades).  
Accurate SBD underpins downstream tasks such as scene detection, video summarisation, and automated editing.

- [Related papers (Hugging Face)](https://huggingface.co/papers/trending?q=shot%20boundary%20detection) • [Model search](https://huggingface.co/models?search=shot%20boundary%20detection)

### [AutoShot](https://github.com/wentaozhu/AutoShot) (2023)  
> *“Robust detection of cuts, dissolves, and fades across diverse datasets.”*  
Open source ✔️ • MIT

### [MSU Shot Boundary Detection Benchmark](https://videoprocessing.ai/benchmarks/shot-boundary-detection.html) (2020–2021)  
Comprehensive benchmark for comparing SBD algorithms on standardised test material.

### [TransNetV2](https://github.com/soCzech/TransNetV2) (2020)  
> *“Lightweight deep network offering fast and accurate SBD suitable for real-time or large-scale pipelines.”*  
Open source ✔️ • Apache-2.0

### [Comparison of SBD Methods](https://github.com/albanie/shot-detection-benchmarks?tab=readme-ov-file) (2016)  
Includes  
[PySceneDetect](https://github.com/Breakthrough/PySceneDetect) (2014–2024, BSD-3),  
[ffprobe/ffmpeg](https://ffmpeg.org/) (LGPL/GPL), and  
[ShotDetect](https://github.com/johmathe/Shotdetect) (2012–2023, GPL-3).  

![PySceneDetect Logo](https://raw.githubusercontent.com/Breakthrough/PySceneDetect/main/website/pages/img/pyscenedetect_logo_small.png)

[⬆️ Back to top](#1-enrichment--etl)

---

## Scene Segmentation {#scene-segmentation}
Scene segmentation groups consecutive shots into semantically coherent scenes, enabling narrative-level understanding.

### [SceneRAG](https://arxiv.org/abs/2506.07600) (2025)  
> *“Unified framework that leverages large language models to segment videos into narrative-consistent scenes by processing ASR transcripts alongside temporal metadata. Initial boundaries are refined through lightweight heuristics and iterative correction. For each scene, the framework fuses visual and textual information to build a knowledge graph for multi-hop retrieval.”*  
Open source planned (check repo).

### [ShotCoL](https://www.amazon.science/blog/automatically-identifying-scene-boundaries-in-movies-and-tv-shows) (Amazon, 2021)  
> *“Self-supervised shot contrastive learning approach (ShotCoL) maximises similarity between neighbouring shots and separates random shots, achieving state-of-the-art accuracy on the MovieNet dataset while using only ~25 % of labels and fewer model parameters.”*  
Closed source ❌

![ShotCoL overview](https://assets.amazon.science/dims4/default/310fcbe/2147483647/strip/true/crop/1921x1081+0+0/resize/1200x675!/format/webp/quality/90/?url=http%3A%2F%2Famazon-topics-brightspot.s3.amazonaws.com%2Fscience%2F9a%2F25%2Faceb07704f37bc0ee6ba2cc7d5c7%2Famazonscience-queryshotdiagram-marvelousmrsmaisel-jul22-v2.jpg)

[⬆️ Back to top](#1-enrichment--etl)

---

## Visual Embeddings {#visual-embeddings}
Multimodal embedding models map images, video frames, and text into a shared representation space for cross-modal search and retrieval.

### [VLM2Vec-V2](https://tiger-ai-lab.github.io/VLM2Vec/) (2025)  
> *“Single multimodal embedding model that can encode images of any resolution and text of any length. Supports instruction-guided representations for task-specific retrieval, outperforming traditional CLIP/BLIP embeddings.”*  
Open source ✔️ • MIT

![VLM2Vec teaser](https://tiger-ai-lab.github.io/VLM2Vec/static/images/teaser.png)

[⬆️ Back to top](#1-enrichment--etl)

---

## Visual Question Answering (VQA) {#vqa}
Visual Question Answering combines image or video understanding with natural-language reasoning to answer free-form questions.  
- [Trending research on Hugging Face](https://huggingface.co/papers/trending?q=VQA)

[⬆️ Back to top](#1-enrichment--etl)

---

## Cinematic Feature Classification {#cinematic}
Researchers are training models to recognise cinematographic properties such as camera angle, framing, lighting, and lens type.

### [ShotBench / ShotVL](https://vchitect.github.io/ShotBench-project/) (2025)  
> *“Benchmark (ShotBench) and specialist model (ShotVL) covering shot size, framing, camera angle, lens type, lighting condition, composition, and camera movement. Highlights understanding gaps in general-purpose VLMs; the 3 B parameter ShotVL matches or exceeds much larger models on several tasks.”*  
Open source ✔️ • Apache-2.0  

![ShotBench cinematic features](https://vchitect.github.io/ShotBench-project/assets/images/overview/figure1.jpg)

[⬆️ Back to top](#1-enrichment--etl)

---

## Video Understanding {#video-understanding}

Understanding moving images at scale involves automatically detecting, describing, and retrieving scenes using multimodal AI models that connect vision, language, and sound.

![Video Understanding Illustration](https://path/to/their/image.jpg)

- [Trending research on Hugging Face](https://huggingface.co/papers/trending?q=video%20understanding)

### [Flash-VStream](https://zhang9302002.github.io/vstream-iccv-page/) (2025)  
> *“Efficient video language model capable of processing extremely long videos in real time. Introduces a Flash Memory module combining a low-capacity context memory for long-range temporal information with a high-capacity augmentation memory for detailed spatial features.”*  
Open source ✔️ (7 B model available on HuggingFace)  

### [Video-STaR](https://github.com/orrzohar/Video-STaR) (2024)  
> *“Self-training framework for video language models that cycles between generating and filtering answers, leveraging existing labelled datasets as weak supervision to improve general video understanding and adaptability to new tasks.”*  
Open source ✔️

### [VideoAgent](https://wxh1996.github.io/VideoAgent-Website/) (2024)  
> *“Agent-based system where a large language model acts as a planner, iteratively identifying key frames and compiling evidence to answer complex questions while processing only a small subset of frames.”*  
Open source ✔️

### [Shot2Story](https://mingfei.info/shot2story/) (2023– )  
> *“Multi-shot video understanding benchmark containing shot-level captions, video summaries, and question–answer pairs supporting single-shot captioning, multi-shot summarisation, and multi-shot QA.”*  
Open source ✔️

### [Eagle 2.5](https://github.com/NVlabs/EAGLE) (2025)  
> *“Next-generation long-context vision-language model tackling reasoning over extended video sequences and high-resolution imagery while addressing training and computational challenges.”*  
Open source ✔️

### [Twelve Labs](https://www.twelvelabs.io/) (2025)  
Commercial platform ❌  
> *“Proprietary models Pegasus and Marengo enable cross-modal retrieval across text, audio, image, and video.”*  
[Playground](https://playground.twelvelabs.io/) • [Models overview](https://www.twelvelabs.io/product/models-overview)

![Marengo embeddings](https://framerusercontent.com/images/l2R9Pj2qWhAP2fSZAGyx0NSDQ.png?width=4799&height=1741)

[⬆️ Back to top](#1-enrichment--etl)

---

## Audio Description {#audio-description}
Audio Description (AD) provides narrated commentary to make visual content accessible.

### [DANTE-AD](https://andrewjohngilbert.github.io/DANTE-AD/) (2025)  
> *“Dual-vision Transformer fusing frame-level and scene-level embeddings with sequential cross-attention to enable context-aware AD over long sequences. Achieves state-of-the-art performance on multiple NLP and LLM metrics.”*  
Open source ✔️ • MIT

### [AutoAD III](https://www.robots.ox.ac.uk/~vgg/research/autoad/) (2024)  
> *“Constructs new aligned video/AD datasets and introduces Q-former architecture and domain-specific evaluation metrics for automatic AD generation.”*  
Open source ✔️ • GPL-3

[⬆️ Back to top](#1-enrichment--etl)

---

## Subtitling {#subtitling}
Automatic subtitling generates speaker-aware transcripts of dialogue with precise timing and character identification.

### [Look, Listen and Recognise](https://www.robots.ox.ac.uk/~vgg/research/look-listen-recognise/) (2023)  
> *“Audio-visual method that creates full transcripts with time-aligned speech segments and speaker labels without requiring face detection or tracking. Evaluated on sitcoms such as Seinfeld, Frasier, and Scrubs.”*  
Open source ✔️ • GPL-3

[⬆️ Back to top](#1-enrichment--etl)

---

## Speaker Detection {#speaker-detection}
Identifying the active speaker is vital for accurate subtitling and dialogue analysis.

### [GestSync](https://www.robots.ox.ac.uk/~vgg/research/gestsync/)  
> *“Determines whether a person’s gestures are correlated with their speech, enabling speaker detection without visible faces. Gesture-based synchronisation is more challenging than lip-sync due to looser correlations.”*  
Open source ✔️ • GPL-3  
[Demo on HuggingFace](https://huggingface.co/spaces/sindhuhegde/gestsync)

[⬆️ Back to top](#1-enrichment--etl)

---

## Summary
These tools illustrate rapid advances in video segmentation, multimodal embedding, and content understanding.  
From low-level shot detection to high-level cinematic analysis and cross-modal retrieval, they form a rich ecosystem for archival enrichment, intelligent search, and innovative user experiences in moving-image collections.

[⬆️ Back to top](#1-enrichment--etl)

-----

## 2. Exploration

This section surveys language-model approaches and exploratory tools for working with complex audiovisual or collection data.

---

## Language Models {#language-models}
*Specify input and output modalities (e.g., image, video, sound, text) and model size where known.*

### [Towards Fine-Grained Video Question Answering](https://arxiv.org/pdf/2503.06820) (25Q1)  
> *“Integrated architecture for video understanding and fine-grained video question answering.”*  
Focuses on **video → text QA**, combining temporal reasoning with detailed spatial analysis.  
Model size not yet specified (research prototype).  
Open source planned (check arXiv updates).  

![Model architecture for Fine-Grained VQA](https://arxiv.org/html/2502.20964v2/x1.png)
*Figure: Architecture from "Towards Fine-Grained Visual Question Answering" (arXiv, 2025).*

[⬆️ Back to top](#2-exploration)

---

## Exploratory Interfaces {#exploratory-interfaces}

### [Collection Space Navigator (CSN)](https://collection-space-navigator.github.io/) (2023)  
> *“The Collection Space Navigator is an explorative visualization tool for researching collections and their multidimensional representations.  
> Designed to better understand multidimensional data, its methods, and semantic qualities through spatial navigation and filtering.  
> CSN can be used with any image collection and customised for specific research needs.”*  

Interactive **image-collection explorer** supporting filtering, dimensionality reduction, and spatial navigation.  
Open source ✔️ • [GitHub repository](https://github.com/Collection-Space-Navigator/CSN) (MIT Licence).  
Try the [Jupyter Notebook](https://github.com/Collection-Space-Navigator/CSN/blob/main/CSN_notebook.ipynb) or [Google Colab demo](https://github.com/Collection-Space-Navigator/CSN/blob/main/CSN_colab.ipynb).

[⬆️ Back to top](#2-exploration)

---

## 3. Retrieval

This section surveys semantic search tools and retrieval-augmented generation (RAG) workflows for video collections.

---

## Semantic Search {#semantic-search}
Approaches that enable search across rich audiovisual data using semantic similarity rather than only keywords.

[⬆️ Back to top](#3-retrieval)

---

## RAGs and Integrated Systems for Video Collections {#rags}
Methods that combine retrieval with generation to support complex video understanding.

### [How We Built Multimodal RAG for Audio and Video](https://www.ragie.ai/blog/how-we-built-multimodal-rag-for-audio-and-video) (July 2025, Ragie.ai)  
Overview of a **video RAG workflow** integrating audio, video, and text for context-aware retrieval and response generation.  
Closed source ❌ (commercial platform).

![Multimodal RAG workflow](https://cdn.prod.website-files.com/668ae09defb59cd58ae9a488/6877eeccfabb5396edc82a35_av-main.png)

---

### [Towards an Improved Video RAG Workflow with Orchestration Support in a Visual Data Management System](https://dl.acm.org/doi/10.1145/3735654.3735945) (June 2025, Intel & IIT Hyderabad)  
> *“Proposes a video RAG workflow that utilises the Visual Data Management System (VDMS) with Kubernetes orchestration to speed video context generation and response time without loss of accuracy.”*  

Defines two retrieval modes:  
* **CRAG** – exhaustive pre-processing converts video clips into long-text documents stored in a vector database.  
* **iRAG** – incremental alternative running lighter AI models for faster context generation; escalates to CRAG only when needed.  
Open source planned (check ACM link for updates).

[⬆️ Back to top](#3-retrieval)

---

### [Reuters Imagen](https://imagen.io/)  
Cloud-based media asset management platform used by archives such as the **Yorkshire Film Archive**.  
Closed source ❌ • commercial SaaS.  
Key features include scalable storage, AI-driven search, and rights-management tools.

[⬆️ Back to top](#3-retrieval)

---

### [VideoRAG](https://github.com/HKUDS/VideoRAG) (Feb 2025, HKU & Baidu)  
> *“Dual-channel architecture combining graph-driven textual knowledge grounding with hierarchical multimodal context encoding to preserve spatiotemporal patterns. Enables unbounded-length video understanding through dynamically constructed knowledge graphs while optimising retrieval efficiency.”*  
Open source ✔️ • Apache-2.0.

![VideoRAG architecture](https://video-rag.github.io/static/images/highlight_video/hl1.png)

[⬆️ Back to top](#3-retrieval)

---

### [Video-RAG: Visually-aligned Retrieval-Augmented Long Video Comprehension](https://video-rag.github.io/) (Dec 2024, Xiamen & Rochester Universities)  
> *“Training-free, cost-effective pipeline that extracts visually-aligned auxiliary texts (audio, OCR, object detection) and feeds them into a large vision–language model alongside video frames and queries. Offers low-compute single-turn retrieval and consistent performance gains on long-video benchmarks.”*  
Open source ✔️ • MIT.

[⬆️ Back to top](#3-retrieval)

---

### Proof-of-Concept: Moving Image Archive ([Stormid](https://stormid.com)) 
Experimental pipeline for archive footage:  
* Scene detection and chapterisation  
* Subtitle-based summaries and titles  
* Frame-content descriptions using OpenAI Vision to compensate for silent footage  
* Word-cloud themes and interactive timelines linking people, places, or brands to specific clips.  
Prototype only – no public code release.

[⬆️ Back to top](#3-retrieval)

---

### [Neuravid](https://www.neuravid.io/)  
Closed source ❌ • commercial platform for **chat-to-video** interaction and semantic retrieval.  
Features include:  
* Conversational search (returns timestamps and action summaries)  
* Automatic transcription and format-specific summaries  
* Speaker detection and multilingual support (40+ languages)  
* Semantic segmentation by chapters and highlight detection  
* Automatic clip generation from long videos.

![Neuravid interface](https://www.neuravid.io/_next/image?url=%2Ffeature-screenshot.png&w=1920&q=75)

[⬆️ Back to top](#3-retrieval)

---

## 4. Interaction & Generative

Interfaces and tools that enable direct interaction with audiovisual collections or generate new outputs from them.

---

## Interfaces {#interfaces}

### [WISE 2](https://gitlab.com/vgg/wise/wise/-/tree/wise2) (2025)  
> *“WISE is a search engine for images, videos, and audio powered by multimodal AI, allowing you to quickly and easily search through large collections of audiovisual media.  
> You can search using natural language, an uploaded image/audio file, or a combination of these modalities.  
> Use WISE locally on your own collections of images/videos.”*  

Open source ✔️ • [GitLab repository](https://gitlab.com/vgg/wise/wise/-/tree/wise2) (licence details in repo).  
Supports **natural-language**, **image**, and **audio** queries for flexible retrieval.

![WISE 2 natural language search](https://gitlab.com/vgg/wise/wise/-/raw/wise2/docs/assets/natural_language_search.png)

[⬆️ Back to top](#4-interaction--generative)

---

## Visualisation {#visualisation}
Visual analytics and generative display methods for enriched exploration of multimedia collections.

[⬆️ Back to top](#4-interaction--generative)

---
## 5. Standards

Benchmarks and evaluation frameworks that assess the capabilities of video-centric large language models.

### [TempCompass: Do Video LLMs Really Understand Videos?](https://llyx97.github.io/tempcompass/) (2024)  
> *“Existing benchmarks fail to provide comprehensive feedback on the temporal perception ability of Video LLMs.  
> Most cannot distinguish between different temporal aspects (e.g., speed, direction) and are limited in task diversity, hindering understanding of how temporal reasoning varies across tasks.”*  

TempCompass tests **temporal reasoning** in Video LLMs, highlighting gaps in how models perceive speed, direction, and other time-based features.  
Integrated into [VLMEvalKit](https://github.com/open-compass/VLMEvalKit), an open-source toolkit for one-command evaluation of large vision–language models.  

![TempCompass overview](https://llyx97.github.io/tempcompass/LLaVA_files/overview.png)

[⬆️ Back to top](#5-standards)

---

## 6. Research Groups and Projects
Key research centres and collaborative initiatives exploring multimodal AI, video understanding, and creative technologies.

- [Oxford Visual Geometry Group (VGG)](https://www.robots.ox.ac.uk/~vgg/) – Pioneers in computer vision, multimodal retrieval, and open-source tool development.  
- [Centre for Creative Arts and Technologies (C-CATS)](https://c-cats.ac/) – Focuses on creative AI applications and interdisciplinary art–tech projects.  
- [Data Competence Centre HERMES – 2nd Data Challenge](https://hermes-hub.de/forschen/datachallenges/challenges/challenge-2025.html) – 2025 competition to develop an **advanced discovery system enabling multimodal search** across 40 hours of .mp4 video (20 h from the German Archives and 20 h from the Netherlands Institute for Sound and Vision). Results expected Dec 2025.

[⬆️ Back to top](#6-research-groups-and-projects)

---

## 7. Related Projects

- [European Film Gateway](https://www.europeanfilmgateway.eu/) – A portal providing access to digitised film heritage from archives across Europe.  
- [Video Browser Showdown](https://videobrowsershowdown.org/) – Annual competition for interactive video retrieval systems.  
- [EUscreen](https://euscreen.eu/) – Platform offering open access to audiovisual heritage from European broadcasters and archives.  
- [Learning on Screen](https://learningonscreen.ac.uk/) – UK educational charity providing access to film and television for teaching and research.  
- [Archives for Education: Make Film History](https://www.archivesforeducation.com/makefilmhistory) – Collaborative project supporting creative reuse of archival footage in education.

[⬆️ Back to top](#7-related-projects)

---