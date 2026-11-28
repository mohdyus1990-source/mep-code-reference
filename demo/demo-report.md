# MEP Code Reference Report — Demo keynotes 1–4 (fictional Ohio commercial building)

> **All inputs are fictional** (see [`demo-input.md`](demo-input.md)). Sources and citation statuses are from a real run on 2026-11-27. Re-check them before any project use; codes and amendments change.

**Mode:** Quick Review · **Date:** 2026-11-27 · **Input:** 4 HVAC keynotes

## 1. Scope and limitation

> This is a research and coordination aid, not a code-compliance certification or professional engineering opinion. Confirm final applicability with the governing AHJ, adopted code, licensed design professional, and project documents.

- **Code basis:** adoption record. Ohio Board of Building Standards (BBS) rules apply statewide to commercial construction.
- **Embedded instructions:** none found.
- **Access:** web search and fetch. State rule PDFs read as extracted text. ICC Digital Codes read in a browser, without accepting its banner. NFPA 80 and NFPA 70 not read.
- **Out of scope:** electrical design beyond naming the clauses it triggers; fire ratings of doors (architectural).

## 2. Code basis

| Code | Edition used | Why | Basis status | Source |
|---|---|---|---|---|
| Ohio Mechanical Code (OAC 4101:2-1 to 2-15) | IMC 2021 Ch. 2–10 and 12–15; IMC 2024 Ch. 11; Ohio amendments effective 10/15/2025 | Adoption record (rule 101.1) | VERIFIED | S1 |
| Ohio Plumbing Code (OAC 4101:3) | IPC 2021 Ch. 2–15; Ohio amendments effective 10/15/2025 | Adoption record | VERIFIED | S3 |
| NFPA 80 / NFPA 70 | Edition per Ohio Building Code Ch. 35 (not checked) | Referenced standard | UNVERIFIED | — |

- **Local amendments:** OMC Oct 2025 rules for Ch. 1, 6 and 9 read in full; 2024 Ch. 3 rule searched. None changes 304.1, 306.1, 307, 601.2, 607.5.2–607.5.4 or 920.2. OPC Oct 2025 changes do not touch 702.5 or Ch. 8. Ohio Ch. 7 and Ch. 8 plumbing rules dated 3/1/2024 not read.
- **Permit date:** unknown. Assumes a submittal under the current OMC/OPC. A BBS draft of proposed building-code rules exists (Sept 2026) and was not checked for mechanical or plumbing changes.
- **Code family:** ICC, set by the state.

## 3. Assumptions and unknowns

- **A1:** Keynote 1 drains discharge into the floor drain as indirect waste.
- **U1:** Door ratings, and whether undercut doors open onto a corridor.
- **U2:** Condensate temperature at the floor drain; whether the humidifier has drain tempering.
- **U3:** Unit heater voltage and disconnect location on the electrical drawings.

## 4. Citation matrix

| ID | Original text | Requirement | Code / section | Paraphrase | Citation status | Governing status | Value check | Notes |
|---|---|---|---|---|---|---|---|---|
| 1a | "…drain pan and duct low-point drain to nearest floor drain" | Humidifier drains to floor drain | IPC 2021 §802.1, §802.3 | Humidifier waste must be indirect, via air gap or air break into a trapped receptor | VERIFIED (S7) | GOVERNING | AMBIGUOUS | Air gap or air break not stated. Model IPC only; Ohio Ch. 8 rule not read. |
| 1b | "Steam trap per manufacturer" | Trap per manufacturer | IMC 2021 §304.1 | Install per listing and manufacturer's instructions | VERIFIED (S4) | GOVERNING | MATCHES | Consistent with §304.1 |
| 1c (implied) | (steam condensate) | Drain piping rated for hot waste | IPC 2021 §702.5 | Above 140°F, drainage piping must be rated for the highest waste temperature | VERIFIED (S8) | GOVERNING | N/A | Ohio Ch. 7 rule of 3/1/2024 not read |
| 1d | "Stainless steel duct 5 ft downstream / 3 ft upstream" | Stainless duct section | — | Manufacturer absorption-distance guidance | NOT FOUND — manufacturer | — | N/A | IMC 2021 §603.4 (SMACNA metal ducts) allows stainless |
| 1e | "Access doors upstream and downstream" | Access to manifold | IMC 2021 §306.1 | HVAC components accessible for inspection, service, replacement | VERIFIED (S4) | GOVERNING | MATCHES | Consistent with §306.1 |
| 1f | "Drip pan under duct" | Auxiliary pan | IMC 2021 §307.2.3 | Auxiliary protection required for cooling coils and fuel-fired appliances only | VERIFIED (S4) | GOVERNING | STRICTER | Design intent for a humidifier |
| 2a | "Undercut doors for transfer air" | Undercut size | — | Airflow sizing | NOT FOUND — design intent | — | N/A | No size stated |
| 2b (implied) | (same) | No transfer through corridors | IMC 2021 §601.2 | Corridors cannot serve as supply, return or transfer paths, except Exceptions 1–4 | VERIFIED (S5) | GOVERNING | AMBIGUOUS | Life-safety; depends on U1 |
| 2c (implied) | (same) | Transfer openings in fire barriers / fire partitions | IMC 2021 §607.5.2, §607.5.3 | Listed fire dampers required unless an exception applies | VERIFIED (S5) | GOVERNING | AMBIGUOUS | Life-safety; depends on U1 |
| 2d (implied) | (same) | Smoke barriers / corridors with smoke-and-draft doors | IMC 2021 §607.5.4 | Listed smoke damper at each air transfer opening | VERIFIED (S5) | GOVERNING | AMBIGUOUS | Life-safety |
| 2e (implied) | (same) | Undercut limit on fire doors | NFPA 80, door clearance section (confirm) | Limits clearance under a fire door | LIKELY | CANDIDATE | AMBIGUOUS | Edition not checked; provisional |
| 3 | "Grilles angled 45 degrees down" | Grille angle | — | Air-throw design | NOT FOUND — design intent | — | N/A | — |
| 4a | "Keep manufacturer's required clearances" | Clearances per manufacturer | IMC 2021 §920.1, §304.1 | Install unit heaters per listing and manufacturer's instructions | VERIFIED (S6, S4) | GOVERNING | MATCHES | Consistent with §920.1 |
| 4b (implied) | (same) | Support | IMC 2021 §920.2 | Supports designed for the load; noncombustible hangers | VERIFIED (S6) | GOVERNING | N/A | — |
| 4c (implied) | (same) | Service space | IMC 2021 §306.1 | 30 in. × 30 in. level working space on the control side | VERIFIED (S4) | GOVERNING | N/A | — |
| 4d (implied) | (same) | Disconnecting means | NFPA 70, Art. 424 (confirm) | Disconnect for fixed space-heating equipment | LIKELY | CANDIDATE | N/A | Life-safety; edition not checked |

## 5. Flags

| # | Consequence if true | Evidence | Governing | Rows | Issue | Suggested action |
|---|---|---|---|---|---|---|
| F1 | Major (life-safety AMBIGUOUS) | Verified | GOVERNING | 2b–2d | Undercut note does not exclude corridor, fire-rated or smoke-rated doors. | Limit undercut transfer to doors in non-rated partitions that do not open onto a corridor; otherwise provide dampers per §607.5.2–607.5.4 or cite a §601.2 exception. |
| F2 | Major (life-safety AMBIGUOUS) | Likely | CANDIDATE | 2e | Undercutting a fire door may exceed the NFPA 80 clearance limit. | Potential Major issue — confirm the NFPA 80 edition and clearance section first. If confirmed, exclude rated doors. |
| F3 | Critical if missing (implied) | Likely | CANDIDATE | 4d | Unit heater disconnect not referenced. | Potential issue — confirm the NFPA 70 edition and Art. 424 section; check the electrical drawings show a disconnect. |
| F4 | Minor (AMBIGUOUS) | Verified (model IPC) | GOVERNING | 1a | Drain-to-floor-drain note does not say "indirect". | Add "via air gap or air break" (§802.3) after checking Ohio's 4101:3-8-01. |
| F5 | Info | Verified | GOVERNING | 1c | Steam condensate may exceed 140°F. | Confirm drain tempering, or that the floor drain and piping are rated for the temperature (§702.5). |

## 6. To Confirm

| # | Document | Sections | Why | Where to read |
|---|---|---|---|---|
| C1 | NFPA 80 (edition per Ohio Building Code Ch. 35) | Door bottom clearance | Row 2e | nfpa.org free access |
| C2 | NFPA 70 (edition per Ohio Building Code Ch. 35) | Art. 424 disconnect; §110.26 | Row 4d | nfpa.org free access |
| C3 | OAC 4101:3-7-01 and 4101:3-8-01 (eff. 3/1/2024) | Changes to §702.5, §802 | Rows 1a, 1c | codes.ohio.gov |
| C4 | Door schedule and door spec | Ratings, corridor walls | U1 | Project documents |
| C5 | BBS proposed rule packages | Pending OMC/OPC update | Governing status | com.ohio.gov |

## 7. Sources consulted (accessed 2026-11-27)

| ID | Title | URL | Type | Result |
|---|---|---|---|---|
| S1 | BBS Amendments Group 105 — OMC, eff. 10/15/2025 | https://dam.assets.ohio.gov/image/upload/com.ohio.gov/DICO/BBS/Rule%20Docs/dico_bbs_omc_amendments_october_2025.pdf | Government-published (final) | Read (PDF text extracted) |
| S2 | 2024 OMC rules combined, eff. 3/1/2024 | https://dam.assets.ohio.gov/image/upload/com.ohio.gov/documents/2024%20OMC%20rules%20combined.pdf | Government-published | Searched |
| S3 | BBS Amendments Group 105 — OPC, eff. 10/15/2025 | https://dam.assets.ohio.gov/image/upload/com.ohio.gov/DICO/BBS/Rule%20Docs/dico_bbs_opc_amendments_october_2025.pdf | Government-published | Read |
| S4 | IMC 2021 Ch. 3 | https://codes.iccsafe.org/content/IMC2021P1/chapter-3-general-regulations | Official publisher | Read (rendered in browser) |
| S5 | IMC 2021 Ch. 6 | https://codes.iccsafe.org/content/IMC2021P1/chapter-6-duct-systems | Official publisher | Read (rendered in browser) |
| S6 | IMC 2021 Ch. 9 | https://codes.iccsafe.org/content/IMC2021P1/chapter-9-specific-appliances-fireplaces-and-solid-fuel-burning-equipment | Official publisher | Read (rendered in browser) |
| S7 | IPC 2021 Ch. 8 | https://codes.iccsafe.org/content/IPC2021P1/chapter-8-indirect-special-waste | Official publisher | Read (rendered in browser) |
| S8 | IPC 2021 Ch. 7 | https://codes.iccsafe.org/content/IPC2021P1/chapter-7-sanitary-drainage | Official publisher | Read (rendered in browser) |
| S9 | OAC 4101:3-8-01, eff. 3/1/2024 | https://codes.ohio.gov/assets/laws/administrative-code/rules/4101/3/4101$3-8-01_eff_3_1_24.pdf | Government-published | Not accessible (download failed) |

## 8. Limitation

This report identifies likely code sources and flags apparent discrepancies. It does not certify compliance. `LIKELY` citations and provisional value checks must be confirmed in the adopted code before use. The Engineer of Record and the AHJ determine applicability.
