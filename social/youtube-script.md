# YouTube video kit

## Title options

1. I Built an AI That Refuses to Make Up Building Code Sections
2. AI for MEP Code Research — Without Hallucinated Citations
3. Checking HVAC Keynotes Against the IMC with Claude (Evidence-First)

**Thumbnail text:** "VERIFIED or it didn't happen" · show a matrix row with a green VERIFIED tag.

## Description

An evidence-first Claude skill for MEP code research. Paste drawing keynotes or spec text; it finds the jurisdiction's adopted code edition, traces each requirement to a section, and labels every citation VERIFIED, LIKELY or NOT FOUND, with a source trail.

Research and citation aid only, not a compliance certification or engineering opinion. All project inputs shown are fictional. Code text is paraphrased; read the codes through the publishers' own viewers. Not affiliated with ICC, IAPMO, NFPA or Anthropic.

Repo: [link]

Chapters:
0:00 The problem: AI invents code sections
0:40 The rule: never invent a citation
1:20 Demo: four HVAC keynotes, Ohio
3:30 Reading the report
5:00 What it caught
6:00 Limits and how to use it

## Script (about 6–7 minutes)

**0:00 — Hook (on camera or voice over a hallucinated answer)**
"Ask a general AI which code section covers a door-undercut note and it'll give you a section number with total confidence. Sometimes it's right. Sometimes it doesn't exist. In MEP review, a wrong citation is worse than no citation. So I built a Claude skill that refuses to guess."

**0:40 — The rule (show SKILL.md, section 1)**
"Three labels. VERIFIED means it read the clause, in the publisher's own text, during this task. LIKELY means it's a good lead you still have to confirm. NOT FOUND means it's not a code item at all: design intent, a manufacturer requirement, or contract scope. And there's a separate check for whether that code even governs your project."

**1:20 — Demo setup (show demo/demo-input.md)**
"Four fictional keynotes for a commercial building in Ohio: a steam humidifier in a duct, door undercuts for transfer air, angled grilles and an electric unit heater. Quick Review mode."

**1:50 — Code basis (screen-record the run, or scroll the report)**
"First it works out which code governs. It doesn't assume 'latest'. It pulls Ohio's own rule PDFs. Ohio's mechanical code is the 2021 IMC, with Chapter 11 from the 2024 IMC, amended in October 2025. The plumbing code is the 2021 IPC."

**2:40 — Reading the source**
"Then it opens the ICC's own code viewer and reads the actual clauses. It doesn't use a summary or a forum post."

**3:30 — The matrix (demo/demo-report.md, section 4)**
"Each keynote becomes atomic requirements. The humidifier note alone splits into six. The steam trap note is consistent with IMC 304.1. The stainless duct length is a manufacturer item, so NOT FOUND. That's honest, not a failure. The drip pan is stricter than code, because 307.2.3 only requires one under cooling coils and fuel-fired appliances."

**5:00 — What it caught (section 5, Flags)**
"Here's the interesting one. 'Undercut doors for transfer air' doesn't exclude corridor doors or rated doors. IMC 601.2 bars corridors from use as an air path, and 607.5 requires dampers at transfer openings in rated walls. Because those are verified and governing, the action is stated directly. The NFPA 80 fire-door limit wasn't read, so that flag says 'confirm first'."

**6:00 — Limits and close**
"It's a research aid. It never says 'compliant'. Paywalled standards like NFPA stay LIKELY unless you supply your licensed copy. The engineer of record and the AHJ decide. Repo link below. Copy the skill folder in and try it on your own notes."

## Recording safety checklist (do this before you hit record)

- [ ] Record from a **clean folder** containing only this repo. Do not record your real project folders.
- [ ] **Hide the Claude sidebar and session list.** Session titles and other installed skills can reveal employer, client or project names.
- [ ] Do not show the **skills list, memory files, `.claude` folders or settings**. They can contain employer-specific content.
- [ ] Do not show your **email address, account menu, file paths with your username, or Dropbox folders**.
- [ ] Use only the **fictional demo input**. Never show real drawings, keynote images, sheet numbers, addresses or project codes.
- [ ] Close email, chat and Teams notifications, and turn on Do Not Disturb.
- [ ] When you show ICC pages, show only short on-screen glimpses, and narrate a paraphrase. Don't scroll through full chapters.
- [ ] Do not accept cookie banners on camera. Dismiss them, or start the recording after they're handled.
- [ ] Check your employer's social media and outside-activity policy before you publish.
