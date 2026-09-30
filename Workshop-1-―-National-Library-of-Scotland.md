_25 September 2026, Glasgow._

This is the first workshop in the ISSA AIMS (AI for Media Sandbox) series, designed in collaboration with [National Library of Scotland](https://movingimage.nls.uk) to discuss the results of the first round of outputs from the [DEERIN blueprint](https://github.com/kingsdigitallab/issa/wiki/DEERIN-Prototypes) prototype.

![The ISSA and NLS teams](https://movingpixel.net/assets/images/NLS_WS1_group_photo.jpg)

* To dive directly into the technical documentation go to [WS1 README](https://github.com/kingsdigitallab/issa/tree/main/workshops/ws1).
* For a high-level analysis of the outputs see [this interactive analysis page](https://kingsdigitallab.github.io/issa/workshops/ws1/issa_ws1.html). 
* For a rigorous quantitative evaluation on a subset of annotated examples see [this file](https://github.com/kingsdigitallab/issa/blob/main/workshops/ws1/catalogue/eval_predictions_v2.py).

## Workshop activities
1. Overview of the project, its objectives and the specific segmentation tasks.
2. Initial exploration of the outputs: KCL processed 385 files ≈ 240hrs of video material, identifying 1,975 programmes, and 9,015 segments within these programmes, plus targeted metadata fields. See the interactive analysis page linked above for more details.
3. Detailed presentation of the processing pipeline, including specific models, tools and processes, hardware, and ~0.72 ratio to real time.
4. Deep-dive qualitative analysis of specific video files (5 files in total), evaluated against the existing and predicted segments and metadata.
5. Presentation and discussion of NLS Moving Image Archive controlled vocabulary, evolution, current use and plans for increased alignment with international standards.
6. Presentation and discussion of NLS metadata evaluation tool, [Paratext](https://github.com/nls-lst/paratext/tree/main), leading to discussion on entity detection and geo-location.
7. Handover of the processed materials, reflection and discussion on next steps and future plans.

## Key findings
- **The local-first open-weights VLM approach is possible**. The proposed ISSA pipeline is viable for targeted segmentation tasks and metadata creation and extraction at scale. Though promising, one of the main challenges is a significant up-front resource cost for setting a stable processing pipeline, capable of producing consistent and reproducible results. Identifying a suitable combination of hardware, model, settings, inference engine, and pre-processing tooling, is time consuming and requires systematic technical experimentation and specific content heuristics. However, once this initial investment is place, the approach does work at scale. This first pass shows that the project's target of processing ~1000 files from five archives is feasible in ~500 GPU hours.
- **Intermediate outputs can be useful byproducts**. Transcriptions and subtitles for example, which KCL produced as part of the processing pipeline, can be "piped out" and be useful for archives as separate outputs. This adds value to the design of the system but created additional storage needs that we had not initially accounted for.
- **A narrow combination of new and existing tasks**. This first round of processing covers existing cataloging tasks that archives do not have the capacity or resource to perform at scale (title-level segmentation and description), as well as new tasks that are only possible through machine processing (granular segmentation and metadata extraction at scale). This design is narrow in scope but the progressive approach from replicating what already exists to creating what doesn't, scaffolds interpretability and we believe ultimately trust.
- **Shallow consistency vs deep drift**. Human cataloging drifts with historical period, reflecting changes in technology and institutional environments. Meta-awareness of this drift makes human annotations highly valuable because they are historically deep. Machine processing lacks this meta-context but synthetic metadata is valuable because it can be much more consistent and perceptually richer at higher volumes. Though these are not in principle mutually exclusive, they are fundamentally different ways of looking and conceptualising the value of screen heritage material.
- **High-quality errors**. There is broad agreement on evaluating system outputs within a margin of error. No one expects these outputs to be perfect and the tolerance for error depends largely on how the outputs will be used and presented to specific audiences. Technical measures of error rates are necessary to evaluate the results, but these need to be paired with qualitative evaluations about the the types and quality of errors. To understand how and why the system fails is highly valuable knowledge that requires innovation in evaluation processes, including feedback loop interfaces for inspection, documentation, and correction, as well as more expressive benchmarks. Continuous and consistent evaluation of machine-generated metadata is a critical and interpretive activity that will likely grow in relevance over the next few years, demanding a new set of skills that cut across screen heritage and computational domains.
- **Multi-pass resilience**. Similar to coding assistants or agentic processes, minor mistakes that occur during the first pass can be detected and sometimes corrected by subsequent processes. This means that errors in the initial output will not necessarily snowball down the line, on the contrary, additional processing can refine the output progressively. We found this effect in two instances: errors in the first pass of outer segmentation are sometimes corrected by the second pass of inner segmentation, and the generated summary at the programme level can sometimes correct transcription mistakes from earlier in the pipeline. This finding offers opportunities for integration into the design of the pipeline.

## Attendees
**NLS**
- Alistair Bell, Head of Moving Image, Sound and Music
- Rob Cawston. Director of Digital and Service Transformation
- Alison Stevenson, Director of Collections, Access and Research
- Mike Saunders, Library Systems Officer
- Ann Cameron, Curator
- Liam Paterson, Curator
- Kay Foubister, Curator
- Gordon Nicol, Software Developer

**KCL**
- [Daniel Chávez Heras](https://movingpixel.net/) (PI)
- [Geoffroy Noël](https://www.kcl.ac.uk/people/geoffroy-noel) (Senior Research Software Engineer, King's Digital Lab)
- [Paul Caton](https://www.kcl.ac.uk/people/paul-caton-1) (Senior Research Software Analyst & Deputy Director, King's Digital Lab)