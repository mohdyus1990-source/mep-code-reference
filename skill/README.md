# MEP Code Reference v1.3 — Evidence-First MEP Code Research

Turn MEP specifications, notes and requirements into auditable code citations for the correct jurisdiction and code edition, without inventing section numbers.

> **Research aid, not compliance certification.** This skill finds and traces code sources and flags apparent discrepancies. It does not certify compliance, give a professional engineering opinion, or replace the Engineer of Record, the AHJ, or a licensed professional.

## Who it's for

- **MEP designers** checking their own notes and specs before issue
- **Design reviewers and QA/QC leads** tracing every requirement to a code source
- **Contractors and subcontractors** checking where a spec requirement comes from before pricing or submitting an RFI
- **Code consultants and plan reviewers** triaging a submittal against the adopted code

## Best use cases

- "Where does this spec requirement come from?" for a whole Division 22/23 section
- Checking drawing keynotes and general notes against the adopted code before issue
- Catching code-basis sheets that list a superseded edition
- Catching notes written for the wrong code family (IPC wording on a UPC job)
- Separating real code requirements from design intent, owner standards and contract scope
- Building the reference list for an RFI response or review comment

## Typical input and output

**Input:** pasted text, a spec section (Word/PDF), drawing keynotes, a calc sheet, or a photo of notes, plus the project city and state (or your code-basis sheet). Optional: your licensed standards PDFs.

**Output:** a structured report with:
1. Limitation notice
2. Code basis table: jurisdiction, family, edition, amendments, and any conflicts
3. Assumptions and unknowns
4. Citation matrix: one row per requirement, with standard, edition, section, paraphrase, citation status (`VERIFIED` / `LIKELY` / `NOT FOUND`), a separate governing status (`GOVERNING` / `PROJECT-STATED` / `CANDIDATE` / `NON-GOVERNING`), and a separate value check (`MATCHES`, `STRICTER`, `LOOSER`, `AMBIGUOUS`, `GAP`, `CONFLICT`, `WRONG CODE FAMILY`, `SUPERSEDED`)
5. Flags with **consequence if true** and **evidence strength** shown separately
6. A To Confirm list
7. Sources consulted, with URLs or file names, page locations and access dates
8. Closing limitation statement

See `examples/` for three full reports.

## How it differs from asking a general AI assistant

| General assistant | This skill |
|---|---|
| Often gives a confident section number from memory | Never invents a section; anything not seen in an original source is `LIKELY (confirm)` |
| Assumes "the code" or the latest edition | Finds the adopted edition, code family and local amendments for your jurisdiction, and flags conflicts with your code-basis sheet |
| Mixes ICC and IAPMO wording | Flags `WRONG CODE FAMILY` and handles jurisdictions where the applicant chooses |
| Treats every note as a code requirement | Separates code from design intent, owner standards, manufacturer and contract scope |
| "Compliant" / "not compliant" | Separate citation status and value check; never certifies compliance |
| No audit trail | Every citation points to a source with URL or file name, page and access date |
| Turns a hunch into "add a fire damper" | Unverified issues are worded "Potential issue — confirm before revising the design" |

## Coverage

- **Primary:** United States — ICC (IBC, IMC, IPC, IFGC, IFC, IECC), IAPMO (UMC, UPC), NFPA including the NEC, ASHRAE, SMACNA, ASME B31, DoD UFC, plus state and local adoptions.
- **Secondary:** England (Approved Documents; BS/CIBSE as paywalled references).
- **Not covered:** other countries' codes (unless you supply the documents or your contract adopts US codes), OSHA, structural/architectural/civil compliance, and compliance certification.

## Limits

- **Paywalled standards.** ASHRAE, SMACNA, ASME, BSI and most NFPA full text can't be read without your licensed copy. Without it, those citations stay `LIKELY`.
- **Blocked viewers.** ICC Digital Codes, IAPMO ePubs and NFPA free access often block plain automated fetching. With a browser tool, ICC and IAPMO pages are usually readable and can be `VERIFIED`. Without one, expect `LIKELY` for model-code sections unless you supply the text. NFPA full text usually needs your own access.
- **Third-party portals** (e.g. UpCodes) and AI-generated page summaries never count as `VERIFIED`.
- **No jurisdiction, no governing citation.** The report gives candidate references only until you provide the jurisdiction or code basis.
- **No web access, no adoption claims.** Without web access it uses only the editions named in your project documents, and never states an adopted edition from memory.
- **Testing status.** Not fully regression-tested. Key behaviours were tested on v1.3, but about 20 wording fixes made after that run have not been re-tested, and a few cases are still open. See `tests/test-results.md` for exactly what was run, and on which version.
- **Local amendments.** It can't guarantee every local amendment was found.

## Install

1. Copy the `mep-code-reference` folder, with all subfolders, into your skills location:
   - **Claude Code:** `~/.claude/skills/mep-code-reference/` (personal) or `.claude/skills/mep-code-reference/` (project).
   - **claude.ai:** zip the folder and upload it as a custom skill (see Anthropic's current Skills documentation for your plan).
2. Keep the folder structure:
   ```
   mep-code-reference/
     SKILL.md
     README.md
     references/standards-catalog.md
     references/output-template.md
     examples/example-1-verified.md
     examples/example-2-edition-and-family-conflict.md
     examples/example-3-likely-and-not-found.md
     tests/test-checklist.md
     tests/test-results.md
   ```
3. Turn on web search (and web fetch where available) for best results.

## First use

Copy, fill in and paste this prompt:

```
Use the mep-code-reference skill.

Project location: [city, state]  (or paste the project's code-basis sheet below)
Code basis (if known): [e.g. 2024 IMC, 2024 UPC, 2023 NEC — or "not known"]
Project type: [e.g. office, hospital, data center, airport terminal, DoD hangar; sprinklered yes/no]
Mode: [Quick Review / Deep Verification]
Attached standards (optional): [list any licensed PDFs you've attached]

Text to check:
[paste spec paragraphs, drawing notes, or calc lines here]
```

What to provide, in order of importance:
1. **Location or code-basis sheet.** Without it you get candidate references only, never governing citations.
2. **The text itself.** Paste it, or attach a spec PDF or a photo of the notes.
3. **Licensed standards PDFs** (optional). These turn paywalled citations (ASHRAE, SMACNA, NFPA) from `LIKELY` into `VERIFIED`.
4. **Known facts** that change the answer, e.g. sprinklered or not, battery chemistry, occupancy, wall fire ratings.

## Getting the best results

- Give the city and state, or paste the project's code-basis sheet.
- Attach your licensed standards PDFs to get `VERIFIED` citations for paywalled documents.
- Ask for **Deep Verification** on items you'll put in an RFI response or review comment.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-11-27 | First release: code basis workflow, separate citation status and value check, audit trail, Quick Review and Deep Verification modes, 3 examples, test checklist (T1–T19). |
| 1.1 | 2026-11-27 | Unknown jurisdiction now gives "basis undetermined" (no default family). Model summaries and third-party portals can never be `VERIFIED`. Flags split into consequence and evidence, with conditional wording for unverified issues. Prompt-injection rule added. Catalog marked as search targets only. Examples labelled reproducible / development / illustrative. Tests T20–T22 added. |
| 1.2 | 2026-11-27 | No-web fallback never states an adopted edition from memory (`adoption unverified`). Example 1 now cites the current UFC 3-410-01 (30 Sep 2026) with public URLs and flags the superseded 2025 C1 copy. Test cases renumbered T1–T23. Added `tests/test-results.md` recording which tests were actually run. |
| 1.3 | 2026-11-27 | Governing status added as a separate field from citation status, so a clause can be seen (`VERIFIED`) without being treated as governing. Direct design actions only on Verified + `GOVERNING`. Test T24 added. 9 high-risk tests run on v1.3; about 20 wording fixes applied from them: permit-date transition rule, life-safety definition, raw-text attempt required before marking a summary `LIKELY`, `UNDETERMINED` / `UNVERIFIED` basis status, applicant-choice value checks per family, and AHJ-designated publisher collections. |

## Update policy

- **Catalog review:** at least every 6 months, and whenever a major code cycle publishes (ICC and IAPMO every 3 years; NFPA and ASHRAE on their own cycles). The review date is at the top of `references/standards-catalog.md`.
- **The skill never relies on the catalog for a citation.** It re-checks editions and adoption during every task, so a stale catalog causes extra searching, not wrong citations.
- **Changes** are logged in the version history above. Rule changes that affect citation status are always listed.
