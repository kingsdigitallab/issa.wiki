_5 November 2026, Manchester._

This is the second workshop in the ISSA AIMS (AI for Media Sandbox) series, designed in collaboration with [North West Film Archive](https://www.mmu.ac.uk/north-west-film-archive) and held at the [School of Digital Arts, Manchester Metropolitan University](https://www.mmu.ac.uk/soda). It carries the conversation and experimentation from the previous workshop around the concept of a *machine-cultivated archive*: a first layer of AI-generated annotation produced at scale, which screen-heritage professionals can then refine, correct and enrich with their expertise. The aim of this workshop was to explore together with the archive, on NWFA's own material, if there is an appetite for AI use in their workflows, and to establish a baseline for where — and how much — of this requires human judgement, as well as how the outputs could feed back into the archive's existing workflows and systems.

![The ISSA and NWFA teams](https://movingpixel.net/assets/images/ISSA/NWFA_WS2_group_photo.jpg)

* For a general overview of how to run the data processing pipeline see [this page](https://github.com/kingsdigitallab/issa/tree/main/workshops).
* To dive directly into the technical documentation specific to this workshop, go to the [WS2 README](https://github.com/kingsdigitallab/issa/tree/main/workshops/ws2).
* For a high-level, interactive data audit of everything that was processed — inputs, label matching, segmentation, metadata, and the annotation results — see [this page](https://kingsdigitallab.github.io/issa/workshops/ws2/issa_ws2_nwfa.html) (The analysis of the manual annotation exercise is section 9).

Information used for the summary below was compiled with [OpenCode](https://opencode.ai/) (Qwen3.8-27B, served through [ARC AI Hub](https://docs.er.kcl.ac.uk/CREATE/ai_hub/)) and reviewed by [Daniel Chávez Heras](https://movingpixel.net/).

## Workshop activities
1. Overview of the project, of the machine-cultivated archive concept, and of the specific tasks for the workshop (DCH).
2. Data audit of the two batches: what the catalogues do and do not hold, the label problem, and the duration asymmetry (DCH).
3. Presentation of the processing pipeline, including the specific models, tools and hardware, and the results of the full run (PC).
4. Deep-dive qualitative analysis of individual files — clip, catalogue record and machine-generated annotation — explored in a side-by-side review interface built on NLS's metadata evaluation tool [Paratext](https://github.com/nls-lst/paratext/tree/main) (all).
5. *AI ethics in the screen archive* (facilitated NG).
6. Downstream opportunities — an ideation session on new processes, services, integrations, benchmarks and risks (all).
7. Wrap-up: handover of the processed material, reproducibility notes, post-workshop activities and next steps.

## Key findings from WS2
- **The label problem is measurable — and repairable at scale.** Machine description does not depend on the barcode, which makes the mismatch testable: 26 of 199 Channel M tapes score a confident label, 106 an ambiguous one, 67 none, and the five tapes NWFA judged independently check the heuristic. Because the candidates come from the whole H22 label list, the opportunity is to re-pair labels to files across the batch, making them accessible as a collection for the first time.
- **Outer segmentation works; the inner unit tends to be an archive decision.** 78.9% of human boundaries land within 10 seconds of the pipeline's (median offset 1.0 second), but *what is a programme in a rushes tape* has no technical answer: the archive must choose the definition of the unit that best suits their needs and intended use, e.g. "the story" (takes collapsed) or "the take" (takes separated). This choice changes the output completely.
- **The pipeline can target NWFA's own vocabulary.** 92.9% of the Film & Video files share at least one subject term with the generated output, and the provenance gap is substantially a naming gap (*Special Interest* vs *Amateur* / *Home Movies*). Re-pointing the model at the archive's controlled lists is a prompt change away — and would contribute to make the outputs directly ingestible. The same plain-English prompt layer could carry collection-specific context — channel information, geographical extent, cues such as rushes versus edited — improving quality and infusing the descriptions with relevant detail, but at the risk of introducing bias (what about a genuine spoof or satire?). Are there better ways to formally record the context, per collection rather than being transient to a prompt — one that keeps the tacit knowledge that senior archivists carry from being lost when they leave, or from remaining hard to share in a structured way?
- **The perceived quality of outputs is consistently 'OK, subject to revision'.** None of the deep-dive outputs was deemed good enough to keep unchecked, but none was deemed inaccurate to the point of being unusable. All of the generated results landed on "it needs tweaks". The shape of the mistakes or issues is also consistent with what was reported on WS1: the model struggles with anything that needs curatorial expertise, historical awareness, or local knowledge. Conversely it performs strongly in terms of breadth, which is specially apparent in the longer synopses that are highly detailed and incorporate subject-specific vocabulary for example in terms of architecture "crenellated stone bridge" or "cones, bobbins, and cheeses" for a textile manufacturing film, where human annotation was not as precise as we discovered during the deep dives. This advanced knowledge would still need human review, raising the question of by whom.
- **The human signal is noisy too.** Inter-annotator agreement is strong on some fields (colour and sound unanimous on all five) and split on others (programme counts 7 of 10, year 2 of 5). There is no definitive ground truth that can be reliably used for all categories at this sampling size. The validation sample can be used as the baseline to calibrate against, but it is likely that the best results come from a combination of both signals, as in Workshop 1. And even then, a level of error can be expected, coming from human or machine annotation and their various combinations. The tolerance to error that comes from automation is a decision for the archives, but any threshold needs to consider that the human baseline is also fallible and prone to inconsistencies due to historical and technological drift. Those inconsistencies can be a valuable record in their own right, and so can the ones generated by AI when understood in their situated contexts.
- **The conversation about AI ethics is a finding for ISSA and an outcome for NWFA.** The most valuable exchanges in the room were between the archive's own young and senior staff, prompted by working with the machine's outputs. The attitudes towards the technology from the past, present and future of the archive surfaced the perceived loss of pleasurable watching, the devaluation of rewarding tasks, and the different risk appetites relative to position and seniority, against the context of changing demands and the wider transformation of screen heritage organisations. The project created the space to debate these issues, and will carry these findings forward to the next workshop.

### NWFA-specific

NWFA shared 400 video files in two deliberately different batches, at opposite ends of the cataloguing spectrum (data audit page, section 1).

**[Channel M](https://en.wikipedia.org/wiki/Channel_M)** — 200 digitised tapes sampled from the news and music output of Channel M, the early local television station for Manchester, which closed in 2012; part of a collection of 1,689 tapes digitised under Heritage 2022 (around 35% of the collection). The delivery sheet carries no descriptive metadata at all — the only content clue is the handwritten label transcription on each tape (median 4 words).

**Film & Video** — 200 films sampled from the wider collection, catalogued to the archive's current standard: a synopsis on all 200 films (median 65 words, no timecodes), index terms (median 31 terms), category, year, colour, sound, duration, producer and place. A rich and representative sample all around.

![The volume of the collection](https://movingpixel.net/assets/images/ISSA/NWFA_WS2_manytapes.jpg)

![The label transcription, as recorded](https://movingpixel.net/assets/images/ISSA/NWFA_WS2_label.jpg)

**The label problem.** NWFA has flagged that a printing error in the barcodes means the label transcription in the Channel M metadata does not match the tape content. The label is the *only* content description these 200 files have; if it cannot be trusted, the files are effectively unreachable. Before any segmentation work, this is a practical problem to solve: can machine-generated description, which never sees the label, measure and repair the mismatch?

The asymmetry shows in duration: the Film & Video material runs to 44.6 hours in total (43.7 in the catalogue — data audit page, section 8), while Channel M carries no durations in its metadata at all, and its delivered files run to 93.4 hours. The pattern is consistent with our conversations with the other ISSA archives: a minority of very well-described material, and a growing amount of material with little or no description that is outpacing cataloguing efforts.

#### What was processed

398 of the 400 files went through the pipeline (200 Channel M, 198 Film & Video): separators detected first, the file cut on them, and each resulting clip described on its own, in two passes — from the pictures and the transcript of any speech. The pipeline does not listen to music or ambient sound (a point that also came up in WS1). The full results are on the data audit page (sections 4–8); the headlines:

- **Outer segmentation.** 365 separators detected and **590 programmes** proposed, covering a median 99.3% of each file. 182 of the 198 Film & Video files resolve to a single programme — the 16 that don't are compilation reels, correctly split into as many as sixteen items — while Channel M is where the structure lives: a median of 1.8 programmes per file, up to 14 on a single tape. One defect: 31 of the 590 programmes (5.3%) are separator residue — colour bars, blank screen — now flagged by the second pass rather than deleted, so they remain auditable.
- **Inner segmentation.** 3,290 timecoded segment items; 40 programmes with none; mixed timecode styles to normalise before navigation use.
- **Rushes tripped the pipeline.** The Channel M rushes were the first material that needed the very general VQA prompt tweaked: items with unorthodox presenting, camera work and highly repetitive segments read as comedy to the model, when they are a normal part of the disposable, pre-production process that video models have probably seen less of in training. The distinction matters to the archive — Nick's point that the catalogue should tell a user upfront that a recording is not a polished piece.
- **Descriptive metadata.** Prose fields come back for essentially every programme; the evidential fields — title, year, credits — only when something on screen states them.
- **Vocabulary.** The prompt targets NWFA's own controlled lists directly: 183 of 197 Film & Video films (92.9%) share at least one subject term with the catalogue, and the provenance gap is substantially a naming gap (*Special Interest* vs *Amateur* / *Home Movies*).
- **Music sessions.** 77 of the 590 programmes carry named bands — 132 different names, each with what it is doing — flagged as a candidate for a dedicated task (and a rights question) rather than folded into the general run.
- **Brand names on screen.** A shop name like *phones4u* never appears in the generated metadata, yet the room agreed it would be valuable for commercial and historical retrieval — and tedious for a person to record at all its instances. The models in fact tend to name such places on their own; building a searchable index of identifiable business and organisation names, with timecodes, alongside the generated catalogue is feasible with this pipeline, and worth exploring if there is appetite.
- **One confabulation, caught and fixed.** In the ten-file working sample, a Film & Video reel came back placed in "Cornwall" — the Calf's Head hotel sign mapped onto the Cornish headland of the same name: wrong in a way an archivist spots instantly, and in a way the catalogue would have prevented; the re-pointed places prompt removed it (thanks to Paul Caton and others who watched the video and caught this).

On positioning, the archive's view is that the machine layer is an option for **volume work** — born-digital and large backlogs — rather than a replacement for the careful cataloguing of the regular Film & Video collection; the example offered for that role was the label-mismatch problem (below).

#### Label matching exercise
This is the archive-specific task of the workshop, and the one the label problem demanded. For each processed Channel M tape, the pipeline's description of it — written from the pictures and the speech, with the pipeline never having seen the label — is embedded together with the archive's *full* H22 label list (around 3,000 labels, not just this batch's 200) using a sentence-embedding model ([all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)); the best candidates are scored against two thresholds that colour each tape green (confident), yellow (plausible but ambiguous) or blank (no candidate clears the bar) (method and per-tape scores: data audit page, section 2).

Of the 199 scored tapes, **26 score green, 106 yellow and 67 blank** — 39 of the yellows are near-ties, where the pool cannot decide. The five tapes NWFA judged independently check the heuristic: none of the four whose labels do not match the content scores green, and the one contested tape does score green — with a *4 Manchester* label, the same programme its spine label names, just not that exact one. Because the candidates come from the whole H22 list, a confident match can point at a label currently sitting on a different tape: instead of correcting 200 labels one at a time, the machine descriptions can be used to re-pair labels to files across the batch.

#### Manual annotation exercise

NWFA created a validation sample: **ten videos — five from each batch — annotated independently by five members of the archive's staff** over a working day, from a template: a label-match verdict per Channel M tape, programme counts and timecodes, year, colour and sound, and free notes (see [data audit page](https://kingsdigitallab.github.io/issa/workshops/ws2/issa_ws2_nwfa.html)).

**The results.** 172 of the 218 human programme boundaries land within 10 seconds of a pipeline boundary (**78.9%**, median offset 1.0 second); the misses concentrate on the contested rushes tape — the pipeline proposes 11 short segments on it, and the annotators count 13 or 14, or one. Programme counts are unanimous on 7 of the 10 videos; year on 2 of the 5 Channel M films; colour and sound on all five. Four of the five label verdicts are unanimous *mismatch*; the fifth is *mixed* — no majority.

**Read together**, the exercise yields three findings. There is more agreement — between annotators, and between annotators and the pipeline — at the **outer** task than the inner: fine-grained chunking is not something the archive does, and the annotators did not agree on what a *programme* is, preferring the term *item* without agreeing on how to define it. The pipeline **lands in the middle of the human range**, where the humans split. And **the human signal is noisy too**: the sample can be used to calibrate against, but it is not a benchmark to beat.

In the review interface, none of the deep-dive outputs was judged "good enough" to keep as is, and none judged to be entirely inaccurate; every file came back as *needs tweaks*, with the corrections captured in a few lines. This suggests that an archivist-in-the-loop is a plausible design pattern for this kind of task.

## AI ethics in the screen archive

The ethics session was facilitated by NWFA, and the younger members of staff — including the interns in the room — brought concerns that proved to be some of the most substantive parts of the day. Two aspects are worth reporting separately: what was discussed, and what the KCL team took from it.

**What was discussed.** The conversation combined two related but separate issues: AI ethics in the broad, and labour displacement in the concrete. Some of the concerns related to the technology and its design were well answered in the room — the models are open-weight and run in a local, controlled environment on KCL infrastructure, the human annotations are not used for training, no material from the collection leaves that infrastructure, and the system does no facial recognition or identification of the people in the material. Broader questions about what this technology means for labour have no definitive answer within the context of the project, although they were very fruitful for discussion: what happens to the labour (in quantity and quality) of screen archive staff when some of the tasks are automated, where the boundary of automation should sit, and how those decisions should be made. This is an open debate that played out internally between different members of the archive and will likely continue beyond the scope of the project.

**Key themes that emerged from this discussion**

- **Devaluation vs displacement.** The young archivists' niche work is deeply embedded in local knowledge and the history of the region — an edge that formalised professions do not have. From this perspective, their jobs might be less exposed to direct displacement than for example software engineers. There is also no conclusive evidence of job displacement for their sector at the time of writing. The underlying issue is that a new technology they did not ask for is knocking at the door, with the credible promise of automating some of their tasks, including those they find to be a rewarding part of the job. The perceived loss is qualitative, and the risk that emerged from the discussion is the progressive devaluation of their activity as more and more tasks are automated.
- **The perceived loss of pleasurable watching.** The room comes alive when the material is shown. The modality of watching was described by archive staff as "a reconstruction puzzle" — combining research with internalised knowledge about the medium and its local context to understand what is on screen. Individually, archivists watch and annotate; together, they discuss, agree, and give reasons for their choices. Seeing the machine watch for them reads as a loss of that pleasure, on top of the stated distrust of automation. The open question for the project is whether and how to design intelligent systems that *enable* that aspect of the work in screen archives — in addition to new kinds of fulfilling tasks that go beyond checking AI's outputs and that have not yet been well articulated.
- **Interpretability cuts both ways.** In one deep dive, the machine labelled a wartime propaganda film *satirical*, and the room could not agree whether the film was intended to be satirical or is only viewed that way with the distance afforded by our historical context. Human viewers have no definitive answer, and this also poses a limit on interpretability, and a clear example of new questions and evidence in these debates that arise as a result of working with AI technologies.

- **Where in the loop?** Most in the room agreed that the outputs of the pipeline were for internal use and not fit for an end user without human supervision. But if the machine-generated summaries and synopses need a human to review them, what is gained through automation? And if they do not, then they are increasingly being engineered to be public-facing with minimal review. The boundaries of use and human review are in flux and not yet settled. Related to this is the cost: *what is the cost of humans watching this same material?* If the perceived advantage of the pipeline is a more economical way of processing material at high volume, the economic case needs at least an estimate of what the same volume of watching and annotating would cost in terms of resource, including the cost of R&D and compute capacity on one side and the cost of opportunity and labour on the other. No estimate like this exists yet.


## Attendees

**North West Film Archive**
- Nick Gladden
- Will McTaggart
- Rachel Conroy
- Una Phillips
- Abbie Brennan
- Nicole Peeters
- Geoff Senior
- Will Crumpton
- Mia Turgoose

**School of Digital Arts, Manchester Metropolitan University**
- Chris Daniels

**Digital Library Services**
- Emily Shields
- David Haigh

**KCL**
- [Daniel Chávez Heras](https://movingpixel.net/) (PI)
- [Geoffroy Noël](https://www.kcl.ac.uk/people/geoffroy-noel) (Senior Research Software Engineer, King's Digital Lab)
- [Paul Caton](https://www.kcl.ac.uk/people/paul-caton-1) (Senior Research Software Analyst & Deputy Director, King's Digital Lab)
