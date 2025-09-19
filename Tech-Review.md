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

## 1. Enrichment/ETL

This page surveys recent research and open source tools that support **video enrichment, segmentation, and multimodal understanding**.  
Where possible, links are provided to papers, benchmarks, and code so readers can explore implementations or replicate results.  
Images illustrate key methods and help partners quickly identify the relevant resources.

---

## Shot Segmentation / Shot Boundary Detection (SBD)

Shot segmentation, also called **shot boundary detection (SBD)**, is the process of dividing a video into its constituent camera shots such as cuts, dissolves, and fades.  
Accurate SBD is a prerequisite for many downstream tasks including scene detection, video summarisation, and automated editing.

- [Camera Shot Boundary Detection – task overview](https://paperswithcode.com/task/camera-shot-boundary-detection)  
- [Performance leaderboard](https://paperswithcode.com/sota/camera-shot-boundary-detection-on-clipshots)

### [AutoShot](https://github.com/wentaozhu/AutoShot) (2023)  
A recent model designed for robust detection of cuts, dissolves, and fades across diverse datasets.

### [MSU Shot Boundary Detection Benchmark](https://videoprocessing.ai/benchmarks/shot-boundary-detection.html) (2020–2021)  
Comprehensive benchmark for comparing SBD algorithms on standardised test material.

### [TransNetV2](https://github.com/soCzech/TransNetV2) (2020)  
Lightweight deep network offering fast and accurate SBD suitable for real time or large scale pipelines.

### [Comparison of SBD Methods](https://github.com/albanie/shot-detection-benchmarks?tab=readme-ov-file) (2016)  
Evaluation of classical and deep learning approaches including  
[PySceneDetect](https://github.com/Breakthrough/PySceneDetect) (2014–2024),  
[ffprobe/ffmpeg](https://superuser.com/a/1256814), and  
[ShotDetect](https://github.com/johmathe/Shotdetect) (2012–2023).

![PySceneDetect Logo](https://raw.githubusercontent.com/Breakthrough/PySceneDetect/main/website/pages/img/pyscenedetect_logo_small.png)

---

## Scene Segmentation

Scene segmentation groups consecutive shots into semantically coherent **scenes**, enabling narrative level understanding.

### [SceneRAG](https://arxiv.org/abs/2506.07600) (2025)  
A retrieval augmented generation framework that uses large language models to segment videos into narrative consistent scenes.  
SceneRAG refines initial ASR based boundaries with lightweight heuristics and builds knowledge graphs that support multi hop retrieval across long sequences.

### [Automatically Identifying Scene Boundaries](https://www.amazon.science/blog/automatically-identifying-scene-boundaries-in-movies-and-tv-shows) (ShotCoL, Amazon, 2021)  
Introduces **Shot Contrastive Learning (ShotCoL)**, a self supervised approach that learns shot representations by pulling together neighbouring shots and pushing apart random ones.  
ShotCoL achieves state of the art accuracy on the MovieNet dataset while using only about 25 percent of the training labels and significantly fewer model parameters.

![ShotCoL overview](https://assets.amazon.science/dims4/default/310fcbe/2147483647/strip/true/crop/1921x1081+0+0/resize/1200x675!/format/webp/quality/90/?url=http%3A%2F%2Famazon-topics-brightspot.s3.amazonaws.com%2Fscience%2F9a%2F25%2Faceb07704f37bc0ee6ba2cc7d5c7%2Famazonscience-queryshotdiagram-marvelousmrsmaisel-jul22-v2.jpg)

*ShotCoL method: contrastive learning groups similar neighbouring shots and separates random shots.*  
*Credit: Gupta Media; stills from **The Marvelous Mrs. Maisel**.*

---

## Visual Embeddings

Multimodal embedding models map images, video frames, and text into a shared representation space.  
Such embeddings enable **cross modal search**, retrieval, and downstream analytics.

### [VLM2Vec-V2](https://tiger-ai-lab.github.io/VLM2Vec/) (2025)  
A universal embedding model adapted from vision language models (VLMs).  
VLM2Vec can encode images of any resolution and text of any length, and it supports **instruction guided representations** for task specific retrieval.

![VLM2Vec teaser](https://tiger-ai-lab.github.io/VLM2Vec/static/images/teaser.png)

*VLM2Vec provides a flexible, instruction following embedding for diverse image text tasks.*

---

## Visual Question Answering (VQA)

Visual Question Answering combines image or video understanding with natural language reasoning to answer free form questions about visual content.

- [Latest VQA papers and code](https://paperswithcode.com/task/visual-question-answering/latest)

---
## Cinematic Feature Classification

Beyond detecting shots and scenes, researchers are training models to recognise **cinematographic properties** such as camera angle, framing, lighting, and lens choice.  
These properties help describe creative intent and support higher level analysis of visual storytelling.

### [ShotBench / ShotVL](https://vchitect.github.io/ShotBench-project/) (2025)  
ShotBench provides a new benchmark (ShotQA dataset) and a specialist model (ShotVL) for expert level cinematic understanding.  
The benchmark covers attributes including shot size, framing, camera angle, lens type, lighting condition, composition, and camera movement.  
Tests reveal significant performance gaps in general purpose vision language models, especially for complex features like lighting and composition.  
ShotVL, a 3B parameter model, matches or exceeds much larger VLMs such as Qwen 32B and Qwen 72B on many tasks, demonstrating the benefit of **specialised classifiers**.

![ShotBench cinematic features](https://vchitect.github.io/ShotBench-project/assets/images/overview/figure1.jpg)

*Example cinematic features captured in the ShotBench benchmark, including camera movement, lighting, composition, shot size, and angle.*  
*Credit: ShotBench Project.*

---

## Video Understanding

Video understanding models aim to analyse **long and complex video streams** by integrating temporal, visual, and sometimes audio or text information.  
These systems support tasks such as summarisation, question answering, content retrieval, and real time analysis.

- [Latest papers and code](https://paperswithcode.com/task/video-understanding/latest)

### [Flash-VStream](https://zhang9302002.github.io/vstream-iccv-page/) (2025)  
An efficient video language model designed for **real time processing of long video streams**.  
Flash-VStream introduces a Flash Memory module with two components:  
a low capacity context memory to capture long range temporal information and  
a high capacity augmentation memory to retrieve detailed spatial features.  
The architecture reduces inference latency and resource usage while maintaining output quality comparable to large VLMs such as Qwen2 VL.

### [Video-STaR](https://orrzohar.github.io/projects/video-star/) (2024)  
A self training framework for video language models that leverages existing labelled datasets as **weak supervision**.  
Video-STaR iteratively generates and filters answers, retaining only those consistent with ground truth video labels.  
This process improves both general video understanding and adaptability to new tasks, making it relevant for projects that must repurpose existing metadata such as clip descriptions for model training.  
[Code repository](https://github.com/orrzohar/Video-STaR).

### [VideoAgent](https://wxh1996.github.io/VideoAgent-Website/) (2024)  
An **agent based system** that uses a large language model as a central planner to reason over long multi modal sequences.  
VideoAgent interacts with subordinate vision language models to iteratively identify key frames and compile the evidence needed to answer complex questions.  
Evaluations on the EgoSchema and NExT QA benchmarks show competitive zero shot accuracy while processing only a small subset of frames.

### [Shot2Story](https://mingfei.info/shot2story/) (2023– )  
A multi shot video understanding benchmark containing shot level captions, video summaries, and question answer pairs.  
The dataset supports tasks such as single shot captioning, multi shot summarisation, and multi shot question answering.  
[Code repository](https://github.com/bytedance/Shot2Story/tree/master/code).

### [Eagle 2.5](https://nvlabs.github.io/EAGLE/) (2025)  
A next generation **long context vision language model** that tackles the challenge of reasoning over extended video sequences and high resolution imagery.  
Despite advances, long context VLMs still face difficulties with dataset construction, training strategies, and computational efficiency.  
[Code repository](https://github.com/NVlabs/EAGLE).

### [Twelve Labs](https://www.twelvelabs.io/) (2025)  
Commercial platform for large scale video search and analysis.  
Its proprietary models Pegasus and Marengo enable any to any retrieval across text, audio, image, and video.  
Marengo excels at creating shared embeddings for powerful cross modal search and recommendation systems.  
[Playground](https://playground.twelvelabs.io/) • [Models overview](https://www.twelvelabs.io/product/models-overview)

![Marengo embeddings](https://framerusercontent.com/images/l2R9Pj2qWhAP2fSZAGyx0NSDQ.png?width=4799&height=1741)

*Marengo converts text, audio, images, and video into shared numerical embeddings for cross modal retrieval.*  
*Credit: Twelve Labs / Marengo.*

---
## Audio Description

Audio Description (AD) provides narrated commentary to make visual content accessible to viewers with visual impairments.  
Recent research focuses on **long form video**, where maintaining coherent storylines across many scenes remains challenging.

### [DANTE-AD](https://andrewjohngilbert.github.io/DANTE-AD/) (2025)  
DANTE-AD introduces a dual vision Transformer architecture that fuses **frame level and scene level embeddings** using a sequential cross attention module.  
This design enables context aware AD over extended sequences and achieves state of the art performance on a range of NLP and LLM based metrics.

![DANTE-AD overview](https://andrewjohngilbert.github.io/DANTE-AD/assets/DANTE-ADWideTeaser.jpg)

*DANTE-AD combines frame and scene visual information with sequential cross attention to generate rich audio descriptions for long videos.*  
*Credit: DANTE-AD Project.*

### [AutoAD III: The Prequel – Back to the Pixels](https://www.robots.ox.ac.uk/~vgg/research/autoad/) (2024)  
This Oxford VGG project tackles the scarcity of high quality AD datasets.  
It introduces two new approaches for constructing aligned video and AD datasets and proposes a Q former based model for automatic description generation.  
The team also provides **new evaluation metrics** tailored to the AD domain, pushing beyond standard NLP measures.

---

## Subtitling

Automatic subtitling aims to generate **speaker aware transcripts** of dialogue with precise timing and character identification.

### [Look, Listen and Recognise](https://www.robots.ox.ac.uk/~vgg/research/look-listen-recognise/) (2023)  
A character aware audio visual method that creates full transcripts with time aligned speech segments and speaker labels.  
The system uses audio visual cues to select high precision exemplars for each character, eliminating the need for face detection or tracking.  
It has been successfully evaluated on popular TV sitcoms such as *Seinfeld*, *Frasier*, and *Scrubs*.

---

## Speaker Detection

Identifying the active speaker in a scene is vital for accurate subtitling, dialogue analysis, and synchronisation of audio visual content.

### [GestSync](https://www.robots.ox.ac.uk/~vgg/research/gestsync/)  
GestSync determines whether a person’s gestures are correlated with their speech, enabling **speaker detection without visible faces**.  
Compared with lip sync approaches, gesture based synchronisation is more challenging because the relationship between voice and body movement is looser.  
The dual encoder model can be trained using self supervised learning and supports applications in audio visual synchronisation and crowd scene speaker identification.  
[Demo on HuggingFace](https://huggingface.co/spaces/sindhuhegde/gestsync)

---

## Summary

The tools presented in this Enrichment / ETL section illustrate rapid advances in **video segmentation, multimodal embedding, and content understanding**.  
From low level shot detection to high level cinematic analysis and cross modal retrieval, these resources form a rich ecosystem that can support archival enrichment, intelligent search, and innovative user experiences in moving image collections.

---

## 2. Exploration
## 3. Retrieval
## 4. Interaction & Generative
## 5. Standards