# Use Cases

Modern moving-image archives hold vast collections of digitised film, video, and broadcast materials. These collections are rich cultural assets, but many files are extremely long, minimally catalogued, and difficult for the public or researchers to discover and use.

As part of the ISSA project, we are developing a series of *use cases* that describe real challenges faced by archivists, technicians, and users across national and regional archives in the UK. These use cases do not describe technical solutions; instead, they articulate **what users need**, **why it matters**, and **how AI-supported workflows might meaningfully improve access, preservation, and reuse**.

Each use case reflects what partners told us in interviews, including direct quotations. They preserve original language and sector terminology to ensure accuracy for developers, stakeholders, and researchers.

The following example focuses on one of the most widespread challenges for archives today: **making long-form, minimally catalogued video files discoverable through automated or semi-automated segmentation.**

---

# Use Case 1  
## Semantic Segmentation at Scale  
**User Type:** Collections manager / archivist

---

## Background & Context

The purpose of this document is to support the design process within KDL SDLC via the definition of use cases or scenarios by user types or personas.

Scenarios are drafted and discussed with the project team. Ideally, use cases should align with high-level requirements defined in the project Product Quote to drive data model definition and development.

Use cases should ideally lead to identification of user testing units later in the evolutionary development cycle.

---

## USER TYPE #1 (Collections manager / archivist)

As an archivist or technician working with long-form digitised content, one of the most pressing challenges is making compilation footage usable, searchable, and visible to the public. Heritage 2022 focused on the preservation of vulnerable collections.

From the H2022 final report:

> “Heritage 2022 was a preservation-led programme to safeguard high-risk, significant collections held by the BFI National Archive and the Regional and National Archives across the UK, which ran from 2017 to 2023. The core rationale for the Heritage 2022 programme is reflected in project documentation as follows: ‘Together, we are racing against time to save our stories before it is too late particularly for those held on […] videotape formats at risk of permanent loss.’  
> The Videotape digitisation strand was the largest of the Heritage 2022 programme’s seven strands, with the ambitious goal of digitising and preserving 100,000 videotape titles into the BFI National Archives Digital Preservation Infrastructure (DPI).”

However, many digitised files now sit inaccessibly on hard drives or LTO tapes. Without meaningful segmentation, these files remain difficult to surface, search, or reuse. As one archivist noted, **“anything that could speed up the cataloguing of this backlog would be helpful” (05.06.2025).**

Across multiple institutions, staff described being overwhelmed by the volume of unsegmented, long-duration video files. These often originate as news rushes, programme compilations, or migrated tapes and were rarely delivered with consistent metadata. Visible separators such as clocks or black frames exist in some cases, but these vary by broadcaster and are unreliable. As one technical lead put it, **“we need a way of interpreting whether the split happened where we expected or not” (05.06.2025).**

The scale of the backlog is significant. One archive reported more than **4,000 long-form files** and up to **50,000 associated records** requiring manual intervention (05.06.2025). Another contributor noted that **“anybody working with broadcasters for a certain period will get this type of problem” (05.06.2025)**, emphasising the sector-wide relevance.

Automated segmentation tools, particularly those using visual separator detection and human-in-the-loop review, offer a promising solution. Where clips lack clear boundaries, alignment with external metadata (e.g., spreadsheets) may support semi-automated cuts. Training models on representative samples would allow scaling across collections and broadcaster styles, turning currently stranded content into accessible, searchable assets.

---

## Title  
**Semantic segmentation at scale**

## Narrative  
As a collections manager at a film and television archive that participated in the Heritage 2022 project, I want to transform a large number of H2022 digitised videotapes into a useful collection for our users.

---

# Acceptance Criteria & Scenarios

---

## Scenario 1 — Traditional computer vision–based segmentation  
**Automatically detect separators to define clip boundaries**

**Given**  
- an H2022 videotape (video file, ~45 minutes long) containing multiple clips (e.g., news rushes, stories, programmes),  
- and a limited set of recurring visual indicators (e.g., black frames, idents, programme plates) between segments,

**When**  
- the archivist or technical specialist runs a semantic segmentation tool or method to process the input video,

**Then**  
- it detects potential boundaries and outputs a list of candidate segments,  
- and the archivist is able to validate or adjust these segments through a human-in-the-loop workflow,  
- and validation includes identifying where separators are missing or historically inconsistent.

**Note:**  
Consistency of separators in time and across archives is key to making this process feasible as a detection problem.

---

## Scenario 2 — Metadata-alignment-based segmentation  
**Segment content without consistent visual separators**

**Given**  
- a long-form video where some metadata exists at the clip/story level but alignment and accuracy are unreliable,  
- and the video may contain segments that are duplicated, missing, or out of order,

**When**  
- the system uses LVM models to caption content and match it to spreadsheet descriptions,

**Then**  
- the system suggests candidate matches between video and metadata records,  
- and the archivist can review and confirm or adjust these matches.

**Note:**  
This frames the task as an alignment problem rather than a separator-detection problem.

---

## Scenario 3 — LVM-based semi-automated segmentation

**Given**  
- inconsistent or inaccurate input files and metadata,  
- and the scale of the target material,

**When**  
- a generalist video understanding model is used to perform automated video segmentation and summarisation,

**Then**  
- the archivist can focus on validating the outputs of automated segmentation.

This scenario shifts the focus from crafting a custom detector or aligning with existing metadata to a semi-automated system that relies on expert validation at the output stage.


# Use Case 2  
## Place-Based Search and Retrieval  
**User Type:** Archivist, Curator, or Outreach Programmer

---

## USER TYPE #2 (Archivist, Curator, or Outreach Programmer)

As an archivist, curator, or outreach programmer, the ability to retrieve and present archival material by place is central to public engagement, especially in community and regional contexts. Many archives hold footage that is not indexed by location, which creates major barriers for outreach. Being regional archives, their audiences have a deep sense of connection with their region, and strengthening community identity through screen culture is an explicit or implicit objective of their public programmes. A sense of place plays a very important role in this process. As one ISSA partner put it:  

> “the first thing people want to see is their hometown. Whether you're going to a care home, a historical society, or a rural community group, place is the entry point. But unless the archive is indexed by place, and many are not, finding relevant material is like searching blind” (01.05.2025).

This challenge is widespread. Archivists described relying on visual clues and local knowledge to identify settings, often manually comparing video frames to maps or known reference points. “Churches are really useful, if you see a church, you’re going to find it,” one explained (01.05.2025). Others spoke of using Google Maps to verify locations when cataloguing, or flagging possible errors in existing metadata. Despite demand for location-based content, a large proportion of relevant material remains hidden due to inconsistent or absent place tags. “I assume there’s more material, but I don’t know because much is uncatalogued,” an outreach officer reflected (01.05.2025).

Technically, this use case builds on emerging practices already under consideration in several institutions. Interviewees mentioned exploring “visual similarity analysis on parts of the archive” and linking video content to still image collections to improve identification (01.05.2025). The proposed solution involves comparing video frames with open-source landmark images, such as those from WikiData or Google Image Search, to detect candidate locations. These would then be flagged for curator validation and used to enrich metadata records.

By enabling place-based retrieval at scale, this approach would support screenings, exhibitions, and local history projects. It would also improve discoverability for community users and researchers, opening up large volumes of underused content and enhancing the social and educational value of screen archives.

---

## Title  
**Place-based search and retrieval**

## Narrative  
As a curator or programmer planning a screening or developing a themed season for a specific community, I want to search the archive so that I can quickly identify relevant material that might be related to a particular town or region, even when the archive items are not explicitly labeled or tagged with geographical information.

---

# Acceptance Criteria & Scenarios

---

## Scenario 1: Detecting landmarks in video using external reference data

**Given**  
- a collection of digital videos with sparse place-based metadata,  
- and a list of reference images from different sources (e.g. WikiData, Web Search, Google Maps) for top landmarks in a town or village,

**When**  
- the system compares video frames with a list of top *n* visual references for a location,

**Then**  
- it identifies candidate segments containing visual matches to known landmarks,  
- and presents these candidate segments in a format suitable for curator inspection.

---

## Scenario 2: Feedback mechanism to enrich metadata

**Given**  
- a video segment positively identified as containing a landmark (e.g. a town hall or statue verified by a curator),  
- and an associated record for that item,

**When**  
- the curator or programmer validates the match,

**Then**  
- the system updates the record tags in the archive’s system,  
- and creates a structured process for incremental enrichment through expert user search and validation.

---

## Scenario 3: Geo-search interface

**Given**  
- an outreach programmer preparing a screening or season (e.g. for a rural or remote audience),  
- and a user interface that allows a curator to search in a map,

**When**  
- the user inputs a location,

**Then**  
- the system searches relevant images, text, and sound that might be related to that place in the archive,  
- and outputs a series of candidate shots for the curator to validate and select from.

# Use Case 3  
## Automated Audio Description of Historical Material  
**User Type:** Outreach Programmer, Accessibility Lead, or Archivist

---

## USER TYPE #3 (Outreach Programmer, Accessibility Lead, or Archivist)

As an outreach programmer, accessibility lead, or archivist, providing inclusive access to screen heritage is increasingly important, especially for public-facing programming and community events. However, archives often lack the resources or capacity to offer consistent audio description across their collections. This use case proposes testing automated audio description tools, such as AutoAD, Look-Listen-Recognise, and the WISE framework developed by Giles et al., to generate first-pass descriptions that can be reviewed, refined, or rejected by human staff.

Across multiple discussions, accessibility was framed as both a moral imperative and a practical challenge. As one team member explained, *we value metadata, we value information, because it helps the discoverability of the collections. The more people can discover it, the more we can create access* (02.05.2025). Another added that *people don’t want the films to sit on the shelves, preserved but not seen* (02.05.2025), highlighting the need to surface content for broader audiences. In many cases, accessibility needs intersect with access and outreach aims, but without structured workflows for description, these goals remain aspirational. In essence, all ISSA partners expressed an interest in making their collections more accessible to a broader set of audiences, and a desire to proactively find these new audiences.

The feasibility of this use case is strengthened by existing experimentation with machine-generated captions, contextual metadata, and film-based tools. One archive already integrates descriptive context fields beneath published films to improve search and engagement, and noted that much of their reuse comes through these enhanced access points (02.05.2025). While current audio description provision is minimal, the appetite for testing scalable and inclusive tools is strong.

One case that came up several times in conversation was the possibility of making material accessible to visually impaired audiences. The process for this is generally by contracting audio description services (AD). These are highly specialised and resource-intensive services that, for example, can be hired for accessible screenings. Audio description is a complex activity because it involves not only describing what is on screen but conveying to an audience the narrative and affective content of the material, honouring its tone and intention, while fitting these descriptions in the gaps between key dialogue, music or other sound elements.

[quote from the transcript, NWFA]

This kind of narrative/emotional description is appealing to researchers in the computer vision and video understanding community. There are prototypes for automated video description tools and systems with the potential of scaling access to audiovisual collections. One of their key difficulties is to obtain high-quality training data to fit their systems to historical material and to validate the outputs of their systems.

[quote from Andrew G. from the meeting/workshop]

This approach would also allow archives to evaluate how automated description compares with human-produced alternatives, explore audience preferences, and ensure any gaps or issues with machine-generated audio descriptions are identified promptly. Given the wider policy context around inclusive cultural provision, introducing AI-based workflows for accessibility would represent a meaningful step forward.

---

## Title  
**Automated audio description of historical material**

## Narrative  
As a programmer or public outreach lead, I want to make archive material accessible to visually impaired audiences, so that they can benefit too from the archive’s holdings and collections.

---

# Acceptance Criteria & Scenarios

---

## Scenario 1: Automated Audio Description

**Given**  
- a digital video file as input,  
- and contextual information about the video, including existing metadata and curatorial/programmer’s input,  
- and a specialist AD generative model,

**When**  
- the system produces an automated AD track,

**Then**  
- the programmer can preview the description alongside the video,  
- and choose whether to accept, edit, regenerate, or reject the generated output,  
- and/or the programmer enables the evaluation of the generated output with a live audience, ideally with a control group.

# Use Case 4  
## Interfaces for Algorithmic Editing and Creative Re-use  
**User Type:** Archivist / Collections Manager

---

## USER TYPE #4 (Archivist / Collections Manager)

As an archivist, digital collections officer, or acquisitions lead, identifying and preserving born-digital video content from platforms like YouTube, TikTok, and livestreams is increasingly central to maintaining a representative record of cultural life. However, workflows for acquiring this material remain underdeveloped across the sector. This use case proposes a system for scanning online platforms using keyword, creator, and geographic filters, and automatically generating metadata and preservation-ready access copies for long-term storage.

Multiple archive representatives confirmed that born-digital video content is both high in cultural value and low in current archival coverage. “We also have the new challenge, we’ve kept digital material as well, of course, but the workflows for that are not really confirmed,” one archivist explained, referring to their institution’s fragmented strategy for managing online content (03.04.2025). Others noted that their systems remain focused on physical formats and digitised material, while digital-native content is “not currently collected from broadcasters,” despite growing need (03.04.2025).

Several institutions acknowledged that these gaps also extend to independent or user-generated digital content, where rights management and metadata are more complex. A participant in one discussion stressed that the lack of standardised ingest or description frameworks for these videos means they often remain outside the archival domain, even when they are clearly of historical or regional significance (14.05.2025). One archivist noted the irony of having “stranded content” that is discoverable but not preserved, and vice versa, material that is preserved but not discoverable (02.05.2025).

Introducing automated systems for capture, metadata generation, and rights tagging would help archives meet evolving expectations around relevance, diversity, and inclusivity. It would also align with long-term preservation goals by establishing clear provenance and access protocols for digital-native materials that are currently at risk of disappearing.

https://github.com/antiboredom/videogrep  
https://antiboredom.github.io/videogrep  
https://www.kasparai.com/  

Creative Reuse

---

## Title  
**Interfaces for algorithmic editing and creative re-use**

## Narrative  
As an archivist responsible for collection development and digital preservation,  
I want to identify, acquire, and catalogue born-digital video content (e.g. YouTube, TikTok, livestreams),  
So that the archive can remain relevant, representative, and future-proofed for researchers and the public.

---

# Acceptance Criteria & Scenarios

---

## Scenario 1: Generate audio description using AI models

**Given**  
- a set of keywords, creators, or geographic filters (e.g. location tags or hashtags),  
- and access to public APIs or scraping tools,

**When**  
- the system scans platforms like YouTube or TikTok,

**Then**  
- it flags candidate videos for acquisition,  
- and generates basic metadata (e.g. title, upload date, tags) for review.

---

## Scenario 2: Assign archival metadata and ensure sustainable access

**Given**  
- a collected born-digital video,  
- and limited or user-generated metadata,

**When**  
- the content is ingested into the archive,

**Then**  
- the system applies a metadata framework suitable for non-broadcast material,  
- and stores preservation and access copies with clear provenance and licensing metadata.
