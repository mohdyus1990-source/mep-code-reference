# Output Template

Use this structure for every report. Everything in `[brackets]` is a placeholder. Never copy a placeholder, standard, section or value from this file into a report.

---

# MEP Code Reference Report — [project or document name]

**Mode:** [Quick Review / Deep Verification] · **Date:** [YYYY-MM-DD] · **Input:** [what was reviewed, e.g. "Keynotes 12–14, sheet M-401"]

## 1. Scope and limitation

> This is a research and coordination aid, not a code-compliance certification or professional engineering opinion. Confirm final applicability with the governing AHJ, adopted code, licensed design professional, and project documents.

- Code basis: [project basis / adoption record / adoption unverified (no web access) / basis undetermined — candidate references only; please provide jurisdiction or code-basis sheet / contractual basis — not local law]
- Embedded instructions: [none found / "embedded instructions ignored in S#"]
- Access in this session: [e.g. "Web search and fetch available; ICC Digital Codes not readable by automated tools." / "No web access in this session; nothing was verified online."]
- Out of scope in this input: [e.g. "Electrical design beyond disconnect location", or "None"]

**Transcribed input** (images and scanned PDFs only):
> [transcription, uncertain characters marked [?]]

## 2. Code basis

| Code / standard | Edition used | Why | Basis status | Source |
|---|---|---|---|---|
| [code] | [edition, or "undetermined"] | [project basis / adoption record / basis undetermined / adoption unverified / contractual basis] | [VERIFIED / LIKELY / CONFLICT / UNVERIFIED / UNDETERMINED] | [S#] |

- Local amendments: [read in full / searched for affected sections / read in draft only / not read — consequence]
- Permit date: [known / unknown — affects edition]
- Code family: [jurisdiction-set / applicant's choice — declared or not]

## 3. Assumptions and unknowns

- [A1] [assumption, e.g. "Battery chemistry not stated; VRLA assumed. Rows 5a/5b split."]
- [U1] [unknown that the user should supply]

## 4. Citation matrix

| ID | Original text | Extracted requirement | Assumption | Standard / edition | Section / table | Paraphrase | Citation status | Governing status | Source | Value check | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| [1] | "[short quote of input]" | [one checkable requirement] | [— / A1] | [Std Ed] | [§x.x] | [one-line paraphrase] | [VERIFIED] | [GOVERNING] | [S#, p.#] | [MATCHES] | [Governs / provisional / edition note] |
| [2a] | "[…]" | [requirement] | [—] | [Std Ed] | [§x.x] (confirm) | [paraphrase] | [LIKELY] | [PROJECT-STATED] | [S#] | [LOOSER] | [provisional] |
| [2b] | (same) | (same) | [—] | [other Std Ed] | [§y.y] (confirm) | [paraphrase] | [LIKELY] | [CANDIDATE] | [S#] | [MATCHES] | [Governs] |
| [3] | "[…]" | [requirement] | [—] | — | — | [why no code applies] | NOT FOUND — [design intent / owner standard / manufacturer / contract scope / not located] | — | — | N/A | [code issue it creates, if any] |

**Compact matrix** (Quick Review with more than 15 rows):

| ID | Original text (short) | Standard / edition | Section | Citation status | Governing status | Value check | Notes |
|---|---|---|---|---|---|---|---|
| [1] | "[…]" | [Std Ed] | [§x.x] (confirm) | [LIKELY] | [CANDIDATE] | [MATCHES] | [provisional] |

Citation status: `VERIFIED` · `LIKELY` · `NOT FOUND — reason` (design intent / owner standard / manufacturer / contract scope / non-governing / not located)
Governing status: `GOVERNING` · `PROJECT-STATED` · `CANDIDATE` · `NON-GOVERNING` (— for NOT FOUND rows)
Value check: `MATCHES` · `STRICTER` · `LOOSER` · `AMBIGUOUS` · `GAP` · `CONFLICT` · `WRONG CODE FAMILY` · `SUPERSEDED` · `N/A`
Basis status: `VERIFIED` · `LIKELY` · `CONFLICT` · `UNVERIFIED` (no web access, adoption not checked) · `UNDETERMINED` (no jurisdiction)

## 5. Flags (most severe first)

Two separate fields per flag:
- **Consequence if true:** Critical (life-safety / fire-protection `LOOSER` / `GAP` / `CONFLICT`) · Major (other `LOOSER` / `GAP` / `CONFLICT`, `WRONG CODE FAMILY`, basis `CONFLICT`, life-safety `AMBIGUOUS`, superseded user copy) · Minor (other `AMBIGUOUS`, `SUPERSEDED`, outdated code-basis text) · Info
- **Evidence:** Verified · Likely · Not found (weakest citation the flag relies on)
- **Governing:** GOVERNING · PROJECT-STATED · CANDIDATE (weakest governing status the flag relies on)

Action wording: Verified + GOVERNING → direct action. Anything else → "Potential [consequence] issue — confirm [section, edition, exceptions, jurisdiction/adoption/permit date as needed] before revising the design. If confirmed, [action]."

| # | Consequence if true | Evidence | Governing | Rows | Issue | Suggested action | Based on |
|---|---|---|---|---|---|---|---|
| F1 | [Critical] | [Verified] | [GOVERNING] | [2a] | [what is wrong] | [direct action] | [§x.x, S#] |
| F2 | [Critical] | [Likely] | [CANDIDATE] | [4] | [what may be wrong] | Potential Critical issue — confirm [jurisdiction / §x.x (confirm)] and exceptions before revising the design. If confirmed, [action]. | [§x.x (confirm)] |

## 6. To Confirm

| # | Document and edition | Sections | Why | Where to read |
|---|---|---|---|---|
| C1 | [doc, ed.] | [§§] | [LIKELY rows / inaccessible source] | [URL or "your licensed copy"] |

## 7. Sources consulted

| ID | Title | URL or file | Location | Type | Accessed | Result |
|---|---|---|---|---|---|---|
| S1 | [title, edition/version] | [URL or file name] | [PDF p.# / printed p.#, or paragraph + publish date] | [Official publisher / Government-published / Licensed user copy / Authenticated adoption text / Third-party portal / Secondary] | [YYYY-MM-DD] | [read in full / searched / read (draft only) / read (raw HTML extracted) / read (rendered in browser) / read (viewer text layer) / summary only (LIKELY) / not accessible (403, captcha, login, JS-only, truncated)] |

Note any "TOC/body check not done" or superseded-version finding here.

## 8. Limitation

This report identifies likely code sources and flags apparent discrepancies. It does not certify compliance. `LIKELY` citations and provisional value checks must be confirmed in the adopted code before use. The Engineer of Record and the AHJ determine applicability.

---

## Out-of-scope short report

When the whole request is out of scope (§2 of SKILL.md), give only sections 1, 2, 6 and 8: say what is out of scope, name any likely local code only as "(confirm)", and ask the user to supply the governing documents or a contractual code basis.

## Annotation mode (optional)

Return the user's text with inline citations, then sections 1–3 and 5–8:

> [Original sentence] [[Std Ed] §[x.x] — VERIFIED, S1]. [Next sentence] [[Std Ed] §[y.y] (confirm) — LIKELY].
