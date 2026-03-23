# 🗂️ **Use Cases**

Modern moving-image archives hold vast collections of digitised film, video, and broadcast materials. These collections are rich cultural assets, but many files are extremely long, minimally catalogued, and difficult for the public or researchers to discover and use.

As part of the ISSA project, we are developing a series of *use cases* that describe real challenges faced by archivists, technicians, and users across national and regional archives in the UK. These use cases do not describe technical solutions; instead, they articulate **what users need**, **why it matters**, and **how AI-supported workflows might meaningfully improve access, preservation, and reuse**.

Each use case reflects what partners told us in interviews, including direct quotations. They preserve original language and sector terminology to ensure accuracy for developers, stakeholders, and researchers.

The following example focuses on one of the most widespread challenges for archives today: **making long-form, minimally catalogued video files discoverable through automated or semi-automated segmentation.**

---

# 🟦 USE CASE 1 — Semantic Segmentation at Scale

## 👤 USER TYPE #1 (Collections manager / archivist)

User type: Collections manager / archivist

As an archivist or technician working with long-form digitised content, one of the most pressing challenges is making compilation footage usable, searchable, and visible to the public. Heritage 2022 focused on the preservation of vulnerable collections.

From the H2022 final report:

> “Heritage 2022 was a preservation-led programme to safeguard high-risk, significant collections held by the BFI National Archive and the Regional and National Archives across the UK, which ran from 2017 to 2023. The core rationale for the Heritage 2022 programme is reflected in project documentation as follows: ‘Together, we are racing against time to save our stories before it is too late particularly for those held on […] videotape formats at risk of permanent loss.’
> The Videotape digitisation strand was the largest of the Heritage 2022 programme’s seven strands, with the ambitious goal of digitising and preserving 100,000 videotape titles into the BFI National Archives Digital Preservation Infrastructure (DPI).”

However, many digitised files now sit inaccessibly on hard drives or LTO tapes. Without meaningful segmentation, these files remain difficult to surface, search, or reuse. As one archivist noted, **“anything that could speed up the cataloguing of this backlog would be helpful” (05.06.2025).**

Across multiple institutions, staff described being overwhelmed by the volume of unsegmented, long-duration video files. These often originate as news rushes, programme compilations, or migrated tapes and were rarely delivered with consistent metadata. Visible separators such as clocks or black frames exist in some cases, but these vary by broadcaster and are unreliable. As one technical lead put it, **“we need a way of interpreting whether the split happened where we expected or not” (05.06.2025).**

The scale of the backlog is significant. One archive reported more than **4,000 long-form files** and up to **50,000 associated records** requiring manual intervention (05.06.2025). Another contributor noted that **“anybody working with broadcasters for a certain period will get this type of problem” (05.06.2025)**, emphasising the sector-wide relevance.

Automated segmentation tools, particularly those using visual separator detection and human-in-the-loop review, offer a promising solution. Where clips lack clear boundaries, alignment with external metadata (e.g., spreadsheets) may support semi-automated cuts. Training models on representative samples would allow scaling across collections and broadcaster styles, turning currently stranded content into accessible, searchable assets.

![alt]("https://emckclac.sharepoint.com/:i:/r/sites/AHkdl/Shared%20Documents/Intelligent%20Systems%20for%20Screen%20Archives%20-%20exploring%20AI%20technologies%20through%20user-centred%20interaction%20in%20audiovisual%20archives/EXTERNAL/1.%20Project%20Management%20%26%20Administration/25th%20March%20ISSA%20Demonstrator%20Event/Use%20Cases%20Pictures/[Segmentation.png](https://emckclac.sharepoint.com/:i:/r/sites/AHkdl/Shared%20Documents/Intelligent%20Systems%20for%20Screen%20Archives%20-%20exploring%20AI%20technologies%20through%20user-centred%20interaction%20in%20audiovisual%20archives/EXTERNAL/1.%20Project%20Management%20%26%20Administration/25th%20March%20ISSA%20Demonstrator%20Event/Use%20Cases%20Pictures/Segmentation.png?csf=1&web=1&e=ckDCGS)?csf=1&web=1&e=ckDCGS")

---

🏷️ Semantic segmentation at scale

🎯 Narrative  
As a collections manager at a film and television archive that participated in the Heritage 2022 project, I want to transform a large number of H2022 digitised videotapes into a useful collection for our users.

---

📌 Scenarios

🟩 **Scenario 1 — Traditional computer vision–based segmentation**  
Automatically detect separators to define clip boundaries.

🟦 **Scenario 2 — Metadata-alignment-based segmentation**  
Segment content without consistent visual separators.

🟨 **Scenario 3 — LVM-based semi-automated segmentation**  
Use generalist models to generate segments with archivist validation.

---

# 🟦 **USE CASE 2 — Place-Based Search and Retrieval**

**User Type:** Archivist, Curator, or Outreach Programmer

---

## 👤 USER TYPE #2 (Archivist, Curator, or Outreach Programmer)

As an archivist, curator, or outreach programmer, the ability to retrieve and present archival material by place is central to public engagement, especially in community and regional contexts. Many archives hold footage that is not indexed by location, which creates major barriers for outreach. Being regional archives, their audiences have a deep sense of connection with their region, and strengthening community identity through screen culture is an explicit or implicit objective of their public programmes. A sense of place plays a very important role in this process. As one ISSA partner put it:

> “the first thing people want to see is their hometown. Whether you're going to a care home, a historical society, or a rural community group, place is the entry point. But unless the archive is indexed by place, and many are not, finding relevant material is like searching blind” (01.05.2025).

This challenge is widespread. Archivists described relying on visual clues and local knowledge to identify settings, often manually comparing video frames to maps or known reference points. “Churches are really useful, if you see a church, you’re going to find it,” one explained (01.05.2025). Others spoke of using Google Maps to verify locations when cataloguing, or flagging possible errors in existing metadata. Despite demand for location-based content, a large proportion of relevant material remains hidden due to inconsistent or absent place tags. “I assume there’s more material, but I don’t know because much is uncatalogued,” an outreach officer reflected (01.05.2025).

Technically, this use case builds on emerging practices already under consideration in several institutions. Interviewees mentioned exploring “visual similarity analysis on parts of the archive” and linking video content to still image collections to improve identification (01.05.2025). The proposed solution involves comparing video frames with open-source landmark images, such as those from WikiData or Google Image Search, to detect candidate locations. These would then be flagged for curator validation and used to enrich metadata records.

By enabling place-based retrieval at scale, this approach would support screenings, exhibitions, and local history projects. It would also improve discoverability for community users and researchers, opening up large volumes of underused content and enhancing the social and educational value of screen archives.

---

🏷️ Place-based search and retrieval

🎯 Narrative  
As a curator or programmer planning a screening or developing a themed season for a specific community, I want to search the archive so that I can quickly identify relevant material that might be related to a particular town or region, even when items are not explicitly labelled.

---

📌 Scenarios

🟩 **Scenario 1 — Detecting landmarks using reference data**  
Identify locations in video by comparing frames with known landmark images.

🟦 **Scenario 2 — Metadata enrichment through feedback**  
Allow curators to validate matches and improve metadata over time.

🟨 **Scenario 3 — Geo-search interface**  
Enable map-based searching to retrieve content linked to specific places.

---

# 🟦 **USE CASE 3 — Automated Audio Description of Historical Material**

**User Type:** Outreach Programmer, Accessibility Lead, or Archivist

---

## 👤 USER TYPE #3 (Outreach Programmer, Accessibility Lead, or Archivist)

As an outreach programmer, accessibility lead, or archivist, providing inclusive access to screen heritage is increasingly important, especially for public-facing programming and community events. However, archives often lack the resources or capacity to offer consistent audio description across their collections. This use case proposes testing automated audio description tools, such as AutoAD, Look-Listen-Recognise, and the WISE framework developed by Giles et al., to generate first-pass descriptions that can be reviewed, refined, or rejected by human staff.

Across multiple discussions, accessibility was framed as both a moral imperative and a practical challenge. As one team member explained, *we value metadata, we value information, because it helps the discoverability of the collections. The more people can discover it, the more we can create access* (02.05.2025). Another added that *people don’t want the films to sit on the shelves, preserved but not seen* (02.05.2025), highlighting the need to surface content for broader audiences. In many cases, accessibility needs intersect with access and outreach aims, but without structured workflows for description, these goals remain aspirational. In essence, all ISSA partners expressed an interest in making their collections more accessible to a broader set of audiences, and a desire to proactively find these new audiences.

The feasibility of this use case is strengthened by existing experimentation with machine-generated captions, contextual metadata, and film-based tools. One archive already integrates descriptive context fields beneath published films to improve search and engagement, and noted that much of their reuse comes through these enhanced access points (02.05.2025). While current audio description provision is minimal, the appetite for testing scalable and inclusive tools is strong.

One case that came up several times in conversation was the possibility of making material accessible to visually impaired audiences. The process for this is generally by contracting audio description services (AD). These are highly specialised and resource-intensive services that, for example, can be hired for accessible screenings. Audio description is a complex activity because it involves not only describing what is on screen but conveying to an audience the narrative and affective content of the material, honouring its tone and intention, while fitting these descriptions in the gaps between key dialogue, music or other sound elements.

This kind of narrative/emotional description is appealing to researchers in the computer vision and video understanding community. There are prototypes for automated video description tools and systems with the potential of scaling access to audiovisual collections. One of their key difficulties is to obtain high-quality training data to fit their systems to historical material and to validate the outputs of their systems.

This approach would also allow archives to evaluate how automated description compares with human-produced alternatives, explore audience preferences, and ensure any gaps or issues with machine-generated audio descriptions are identified promptly. Given the wider policy context around inclusive cultural provision, introducing AI-based workflows for accessibility would represent a meaningful step forward.

---

🏷️ Automated audio description of historical material

🎯 Narrative  
As a programmer or outreach lead, I want to make archive material accessible to visually impaired audiences, so that they can benefit from the archive’s collections.

---

📌 Scenarios

🟩 **Scenario 1 — Automated audio description generation**  
Generate draft audio descriptions using AI tools, with human review and refinement.

---

# 🟦 **USE CASE 4 — Interfaces for Algorithmic Editing and Creative Re-use**

**User Type:** Archivist / Collections Manager

---

## 👤 USER TYPE #4 (Archivist / Collections Manager)

As an archivist, digital collections officer, or acquisitions lead, identifying and preserving born-digital video content from platforms like YouTube, TikTok, and livestreams is increasingly central to maintaining a representative record of cultural life. However, workflows for acquiring this material remain underdeveloped across the sector. This use case proposes a system for scanning online platforms using keyword, creator, and geographic filters, and automatically generating metadata and preservation-ready access copies for long-term storage.

Multiple archive representatives confirmed that born-digital video content is both high in cultural value and low in current archival coverage. “We also have the new challenge, we’ve kept digital material as well, of course, but the workflows for that are not really confirmed,” one archivist explained, referring to their institution’s fragmented strategy for managing online content (03.04.2025). Others noted that their systems remain focused on physical formats and digitised material, while digital-native content is “not currently collected from broadcasters,” despite growing need (03.04.2025).

Several institutions acknowledged that these gaps also extend to independent or user-generated digital content, where rights management and metadata are more complex. A participant in one discussion stressed that the lack of standardised ingest or description frameworks for these videos means they often remain outside the archival domain, even when they are clearly of historical or regional significance (14.05.2025). One archivist noted the irony of having “stranded content” that is discoverable but not preserved, and vice versa, material that is preserved but not discoverable (02.05.2025).

Introducing automated systems for capture, metadata generation, and rights tagging would help archives meet evolving expectations around relevance, diversity, and inclusivity. It would also align with long-term preservation goals by establishing clear provenance and access protocols for digital-native materials that are currently at risk of disappearing.

---

🏷️ Interfaces for algorithmic editing and creative re-use

🎯 Narrative  
As an archivist responsible for collection development and digital preservation, I want to identify, acquire, and catalogue born-digital video content so that the archive remains relevant, representative, and future-proofed.

---

📌 Scenarios

🟩 **Scenario 1 — Automated discovery of born-digital content**  
Identify candidate videos using keywords, creators, or geographic filters.

🟦 **Scenario 2 — Metadata generation and ingestion**  
Generate and apply metadata to support preservation and access.

---
