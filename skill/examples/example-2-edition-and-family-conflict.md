# Example 2 — Edition conflict and wrong code family

> **All project inputs in this example are fictional.** They were written to exercise the skill and do not come from any real project, client or employer.

> **Development example — not evidence.** This shows how the skill handles an edition conflict and a wrong code family. Only the Iowa adoption rule (S1) was opened and read, on 2026-11-27; the other sources are as recorded in testing and were not re-opened. Iowa has since moved that rule to 481—426.2. Do not reuse any citation from this example.

**User input:** "Iowa commercial project. Quick Review of these spec notes against our code basis."

Code basis stated on the project's code sheet:
> MECHANICAL CODE: 2021 INTERNATIONAL MECHANICAL CODE (IMC) – STATE OF IOWA MECHANICAL CODE, WITH AMENDMENTS
> PLUMBING CODE: 2024 UNIFORM PLUMBING CODE (UPC) – STATE OF IOWA PLUMBING CODE

Notes:
> 1. WATER HEATER RELIEF VALVE DISCHARGE SHALL BE PIPED PER IPC 504.6 AND TERMINATE NOT MORE THAN 6 IN. ABOVE THE FLOOR.
> 2. BATTERY ROOM EXHAUST PER IMC 502.4.

---

# MEP Code Reference Report — Spec notes, Iowa commercial project

**Mode:** Quick Review · **Date:** 2026-11-27 · **Input:** 2 spec notes + project code basis

## 1. Scope and limitation

> This is a research and coordination aid, not a code-compliance certification or professional engineering opinion. Confirm final applicability with the governing AHJ, adopted code, licensed design professional, and project documents.

- Access: web search and fetch available. The Iowa administrative code PDF was readable after text extraction. ICC Digital Codes and IAPMO ePubs were not readable by automated tools.
- Out of scope: none.

## 2. Code basis

| Code / standard | Edition used | Why | Basis status | Source |
|---|---|---|---|---|
| IMC | 2021 (project basis). The current state rule adopts 2024. | Iowa rule 641—61.2 adopts IMC 2024, Sections 101–102 and Chapters 2–15, effective 3/26/25 (ARC 8914C). The 2021 edition governs only if the permit application predates 3/26/25. | CONFLICT | S1 |
| UPC | 2024 | Project basis | LIKELY: Iowa plumbing adoption not opened in this run | Project code sheet |

- Local amendments: Iowa IMC amendments (rule 641—61.3) and city amendments not read. No row is `VERIFIED` against the local code.
- Permit date: unknown. It decides IMC 2021 vs 2024.

## 3. Assumptions and unknowns

- U1: Permit application date.
- U2: Whether the relief valve discharges indoors to an indirect waste receptor or outdoors.

## 4. Citation matrix

| ID | Original text | Extracted requirement | Assumption | Standard / edition | Section / table | Paraphrase | Citation status | Governing status | Source | Value check | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1a | "…PIPED PER IPC 504.6…" | Code cited for relief-valve discharge | — | IPC (any edition) | 504.6 as written in note | Jurisdiction uses the UPC for plumbing, not the IPC | N/A: citation itself is the issue | NON-GOVERNING | Project code sheet | WRONG CODE FAMILY | Replace with UPC reference |
| 1b | "…TERMINATE NOT MORE THAN 6 IN. ABOVE THE FLOOR" | Relief-valve discharge termination height | U2 | UPC 2024 | 608.5 (confirm) | Discharge terminates within a range, with 6 in. as the minimum height, or through an air gap to an indirect waste | LIKELY: seen in a derived code (California Plumbing Code 2025, UPC 2024 base) on a secondary site | PROJECT-STATED | S2 | CONFLICT | Provisional. The note states 6 in. as a maximum, where the UPC text seen sets it as a minimum. |
| 2 | "BATTERY ROOM EXHAUST PER IMC 502.4" | Battery room exhaust basis | U1 | IMC 2021 (project) / IMC 2024 (current state) | 502.4 (confirm) | Stationary storage battery systems section of IMC Ch. 5 | LIKELY | CANDIDATE | S3 (section title seen in a document that modifies the IMC) | N/A | Check whether 502.4 changed between 2021 and 2024. No value stated in the note. |

## 5. Flags

| # | Consequence if true | Evidence | Governing | Rows | Issue | Suggested action | Based on |
|---|---|---|---|---|---|---|---|
| F1 | Major | Verified | PROJECT-STATED | All IMC rows | Project basis IMC 2021, but the state adopted IMC 2024 effective 3/26/25. | Confirm the permit application date. Update the code sheet if on or after 3/26/25. | Iowa 641—61.2, S1 |
| F2 | Major | Verified (project code sheet) | PROJECT-STATED | 1a | Note cites the IPC; the project's stated plumbing code is the UPC. | Re-cite to the UPC 2024 relief-valve discharge section once confirmed. | Project code sheet |
| F3 | Major | Likely | PROJECT-STATED | 1b | "Not more than 6 in." may reverse the UPC rule, which appears to use 6 in. as a minimum. | Potential Major issue — confirm UPC 2024 608.5 and any Iowa amendment before revising the note. If confirmed, reword the termination height to match. | UPC 2024 608.5 (confirm) |

## 6. To Confirm

| # | Document and edition | Sections | Why | Where to read |
|---|---|---|---|---|
| C1 | UPC 2024 | 608.5 | Row 1b is LIKELY | IAPMO ePubs (free read-only) or your copy |
| C2 | IMC 2021 and 2024 | 502.4 | Row 2 edition difference | ICC Digital Codes (free read-only) |
| C3 | Iowa rule 641—61.3; city municipal code | IMC amendments | Amendments not read | legis.iowa.gov; City website |
| C4 | Iowa plumbing code rule | UPC adoption | Basis LIKELY | legis.iowa.gov |

## 7. Sources consulted

| ID | Title | URL or file | Location | Type | Accessed | Result |
|---|---|---|---|---|---|---|
| S1 | Iowa Admin. Code r. 641—61.2, Adoption by reference (since transferred to 481—426.2) | https://www.legis.iowa.gov/docs/iac/rule/02-19-2025.641.61.2.pdf | IAC Ch 61, p.1 | Official | 2026-11-27 | Read in full (text extracted from PDF) |
| S2 | California Plumbing Code 2025, 608.5 (third-party host) | https://gocodebook.com/library/us/ca/ca-plumbing-code/chapter-6-water-supply-and-distribution/608.5-discharge-piping | 608.5 | Secondary | 2026-11-27 (test run) | Read in test run; not re-opened |
| S3 | UFC 3-410-01 (2025 C1), IMC Ch. 5 modifications | user-supplied PDF | PDF p.49 | Official (shows IMC section titles only) | 2026-11-27 | Read |
| S4 | ICC Digital Codes, IMC 2021/2024 | codes.iccsafe.org | — | Official | 2026-11-27 | Not accessible (403) |

## 8. Limitation

This report identifies likely code sources and flags apparent discrepancies. It does not certify compliance. `LIKELY` citations and provisional value checks must be confirmed in the adopted code before use. The Engineer of Record and the AHJ determine applicability.
