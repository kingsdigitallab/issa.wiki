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
## 2. Exploration
## 3. Retrieval
## 4. Interaction & Generative
## 5. Standards