# Example 1 — Verified citations, with a superseded user copy

> **All project inputs in this example are fictional.** They were written to exercise the skill and do not come from any real project, client or employer.

> **Reproducible example — public sources included.** Both sources are public-release DoD documents with direct URLs (S1, S2 below). Both were opened and read on 2026-11-27. You can reproduce every VERIFIED row by opening them. Do not reuse these citations on a project without re-checking the current UFC version on wbdg.org; UFCs change often.

**User input:** "Fictional Air Force training facility. Check these AHU-3 notes against the UFC. Deep Verification." Attached file: `UFC 3-410-01 HVAC 2025 C1.pdf`.

> 1. AHU-3 VENTILATION AIR: SIZE PER THE ASHRAE 62.1 VENTILATION RATE PROCEDURE.
> 2. AHU-3 TO MODULATE OUTSIDE AIR FROM A RETURN-AIR CO2 SENSOR (DEMAND-CONTROLLED VENTILATION).
> 3. ECONOMIZER CHANGEOVER BY DIFFERENTIAL ENTHALPY.
> 4. ONE COMBINED OUTSIDE AIR DAMPER SERVES BOTH ECONOMIZER AND MINIMUM OUTSIDE AIR.

---

# MEP Code Reference Report — AHU-3 notes, fictional Air Force training facility

**Mode:** Deep Verification · **Date:** 2026-11-27 · **Input:** 4 AHU-3 notes

## 1. Scope and limitation

> This is a research and coordination aid, not a code-compliance certification or professional engineering opinion. Confirm final applicability with the governing AHJ, adopted code, licensed design professional, and project documents.

- **Code basis:** UFC 3-410-01. The user's copy is superseded (see F1).
- **Access:**
  - The user-supplied PDF was read, with text extracted and page numbers tracked.
  - wbdg.org and digital.wbdg.org were read through a browser, because plain fetch returns an empty page shell.
  - The user's file is byte-identical to the public PDF at S2 (matching SHA-256).
- **Embedded instructions:** none found.
- **Out of scope:** none.

## 2. Code basis

| Code / standard | Edition used | Why | Basis status | Source |
|---|---|---|---|---|
| UFC 3-410-01 (current) | Digital version dated 30 September 2026 (wbdg: publish 2 Jul 2026, change 30 Sep 2026) | wbdg lists this version as Active | CONFLICT | S1, S3 |
| UFC 3-410-01 (user's copy) | 28 July 2025, Change 1, 23 January 2026 | Supplied by the user. wbdg lists it under Superseded Versions. | CONFLICT | S2, S3 |
| IMC (as modified by UFC) | Not determined | The UFC makes the IMC the DoD mechanical code, as modified (current para. 1-3). The edition is not named there. | LIKELY: set by UFC 1-200-01, not checked | S1 |
| ASHRAE 90.1 | Not determined | Referenced by the UFC for economizer high-limit setpoints | LIKELY | S1 |

- **Why CONFLICT:** which UFC version governs depends on the project's design-contract date under UFC 1-200-01, and that date is unknown.
- **Citations:** each row cites the current version and notes the matching paragraph in the user's copy. All four requirements read the same in both versions; only the paragraph numbers changed. Because both possible governing versions were checked and contain the same requirement, rows 1, 2, 3a and 4 are `GOVERNING` even though the version question is open. Row 3b is `CANDIDATE`, because the ASHRAE 90.1 edition is not determined.
- **Local amendments:** not applicable (federal project).

## 3. Assumptions and unknowns

- **A1:** The project is Air Force, as stated by the user. Row 2 depends on this.
- **A2:** AHU-3 is a built-up or custom air handler, not a packaged unit with integral economizer control. Row 4 depends on this.
- **U1:** Design-contract date. It decides which UFC version governs.
- **U2:** Whether the AHJ and real property owner approved CO2 DCV.

## 4. Citation matrix

| ID | Original text | Extracted requirement | Assumption | Standard / edition | Section / table | Paraphrase | Citation status | Governing status | Source | Value check | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | "…SIZE PER THE ASHRAE 62.1 VENTILATION RATE PROCEDURE" | Min. OA method = 62.1 VRP | — | UFC 3-410-01 (30 Sep 2026) | 2-2.4.1, replacement of IMC 401.1 | Comply with ASHRAE 62.1 and use the ventilation rate procedure for minimum outdoor air | VERIFIED | GOVERNING | S1 | MATCHES | Governs. Same text at 3-2.4.1 in the 2025 C1 PDF (S2, PDF p.46 / printed p.36). |
| 2 | "…MODULATE OUTSIDE AIR FROM A RETURN-AIR CO2 SENSOR" | OA reset by CO2 DCV | A1, U2 | UFC 3-410-01 (30 Sep 2026) | 2-2.4.1, replacement of IMC 401.1 | For Army and Air Force projects, CO2 sensors for ventilation control are prohibited unless approved by the AHJ and the real property owner | VERIFIED | GOVERNING | S1 | CONFLICT | Same text at 3-2.4.1 in S2. The commentary allows CO2 sensors for monitoring only (S2). |
| 3a | "…CHANGEOVER BY DIFFERENTIAL ENTHALPY" | Economizer high-limit type | — | UFC 3-410-01 (30 Sep 2026) | 1-10 Economizer | Air-side economizers use fixed dry-bulb high-limit shutoff | VERIFIED | GOVERNING | S1 | CONFLICT | Governs. In S2 this paragraph is 2-6 in the body but 2-8 in the table of contents (PDF p.26 / printed p.16). |
| 3b | (same) | High-limit setpoint | — | ASHRAE 90.1 (edition not determined) | Ch. 6 "High-Limit Shutoff" paragraph (confirm) | Setpoint no higher than the 90.1 values | LIKELY | CANDIDATE | S1 (cited by UFC); 90.1 not opened | N/A | No setpoint given in the note |
| 4 | "ONE COMBINED OUTSIDE AIR DAMPER SERVES BOTH…" | Damper arrangement | A2 | UFC 3-410-01 (30 Sep 2026) | 1-10 Economizer | Separate dampers for economizer operation and for ventilation air, except packaged units with integral economizer control | VERIFIED | GOVERNING | S1 | CONFLICT | Same text at 2-6 in S2. If AHU-3 is a packaged unit with integral economizer control, re-check: may be N/A. |

## 5. Flags

| # | Consequence if true | Evidence | Governing | Rows | Issue | Suggested action | Based on |
|---|---|---|---|---|---|---|---|
| F1 | Major | Verified | GOVERNING | All | The attached UFC (2025 C1) is superseded. The current version is dated 30 Sep 2026, and paragraph numbers changed (e.g. 3-2.4.1 → 2-2.4.1; 2-6 → 1-10). | Confirm the design-contract date and which UFC version it invokes. Update references in project documents to the governing version. | S3 |
| F2 | Major | Verified | GOVERNING | 2 | CO2 DCV is prohibited on Air Force projects without approval from the AHJ and the real property owner. | Delete the CO2 reset, or obtain and record written approval. CO2 sensors for monitoring only remain allowed. | UFC 3-410-01 2-2.4.1, S1 |
| F3 | Major | Verified | GOVERNING | 3a | Differential enthalpy high-limit conflicts with the required fixed dry-bulb high-limit. | Change to fixed dry-bulb high-limit, with the setpoint per ASHRAE 90.1. | UFC 3-410-01 1-10, S1 |
| F4 | Major | Verified | GOVERNING | 4 | A single shared damper conflicts with the separate-damper requirement. | Show separate economizer and minimum OA dampers, unless AHU-3 is a packaged unit with integral economizer control. | UFC 3-410-01 1-10, S1 |
| F5 | Info | Verified | — | 3a, 4 | In the superseded PDF, the table of contents and the body number the Economizer paragraph differently. | Cite by paragraph title and version date as well as number. | S2 |

## 6. To Confirm

| # | Document and edition | Sections | Why | Where to read |
|---|---|---|---|---|
| C1 | Design contract / UFC 1-200-01 | Governing UFC version; IMC edition | Basis CONFLICT; IMC edition not determined | Project contract; wbdg.org |
| C2 | ASHRAE 90.1 (edition per UFC 1-200-01) | Ch. 6 high-limit shutoff | Row 3b setpoint | Your licensed copy |

## 7. Sources consulted

| ID | Title | URL or file | Location | Type | Accessed | Result |
|---|---|---|---|---|---|---|
| S1 | UFC 3-410-01 Heating, Ventilating and Air Conditioning, digital version dated 30 September 2026 | https://digital.wbdg.org/criteria/3d1fc2f6-4742-4c3a-b919-1830a5b1c598/latest (resolved to https://digital.wbdg.org/versions/c2b972c3-25e5-42ec-8cc2-0c0f70046f28) | Para. 1-3; 1-10; 2-2.4.1 (digital, no page numbers) | Government-published | 2026-11-27 | Read (rendered page; text searched) |
| S2 | UFC 3-410-01, 28 July 2025, Change 1, 23 January 2026 | https://www.wbdg.org/FFC/DOD/UFC/ufc_3_410_01_2025_c1.pdf. User file `UFC 3-410-01 HVAC 2025 C1.pdf` is identical (SHA-256 0a86f5c8dbf7950ae6be6f48f1317dce2a4e619efd12c0757c64bc0ae459be8c). | PDF p.11 (1-5); p.26 (2-6); p.46 (3-2.4.1) | Government-published (superseded) | 2026-11-27 | Read in full (text extracted) |
| S3 | WBDG page: UFC 3-410-01 | https://www.wbdg.org/dod/ufc/ufc-3-410-01 | Status: Active, publish 2 Jul 2026, change 30 Sep 2026. 2025 C1 listed under Superseded Versions. | Government-published | 2026-11-27 | Read (rendered page) |

## 8. Limitation

This report identifies likely code sources and flags apparent discrepancies. It does not certify compliance. `LIKELY` citations and provisional value checks must be confirmed in the adopted code before use. The Engineer of Record and the AHJ determine applicability.
