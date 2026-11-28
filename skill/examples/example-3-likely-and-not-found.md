# Example 3 — Basis undetermined: LIKELY and NOT FOUND

> **All project inputs in this example are fictional.** They were written to exercise the skill and do not come from any real project, client or employer.

> **Illustrative example — citations must not be reused.** This shows report behaviour when no jurisdiction is given and no source is opened (Quick Review). Every reference is a non-governing candidate from catalog hints or memory. None of them is evidence.

**User input:** "Quick look — what codes are behind these keynotes? Don't ask questions." (No location given.)

> 12 INSTALL TRANSFER DUCT AS LOW AS PRACTICAL, ABOVE THE BATTERY RACKS. PROVIDE A WEIGHTED BACKDRAFT DAMPER, BASIS OF DESIGN PER SPECIFICATION, SET TO STAY CLOSED UP TO 0.12" W.G. AND OPEN ABOVE IT, AIRFLOW FROM ELECTRICAL ROOM TO BATTERY ROOM.
> 13 MECHANICAL CONTRACTOR FURNISHES HOA STARTER FOR EXHAUST FAN; ELECTRICAL CONTRACTOR INSTALLS. HOA IS NOT THE LOCAL DISCONNECT. ELECTRICAL PROVIDES FAN DISCONNECT IN THE MECHANICAL VESTIBULE.
> 14 UNIT HEATER TO BE RUNNING BEFORE THE SPRINKLER SYSTEM IS FILLED.

---

# MEP Code Reference Report — Keynotes 12–14

**Mode:** Quick Review · **Date:** 2026-11-27 · **Input:** 3 keynotes (fictional battery room)

## 1. Scope and limitation

> This is a research and coordination aid, not a code-compliance certification or professional engineering opinion. Confirm final applicability with the governing AHJ, adopted code, licensed design professional, and project documents.

- Code basis: **basis undetermined — candidate references only.** No jurisdiction was given, so no code family or edition has been selected as governing.
- Access: Quick Review. No sources were opened, so nothing is `VERIFIED`.
- Embedded instructions: none found.
- Out of scope: none.
- **To get governing citations, provide the project city and state, or the project's code-basis sheet.**

## 2. Code basis

| Code / standard | Edition used | Why | Basis status | Source |
|---|---|---|---|---|
| Building, mechanical, fire codes | Undetermined (ICC or IAPMO family, edition unknown) | No jurisdiction | UNDETERMINED | — |
| Electrical code (NFPA 70 / NEC) | Edition undetermined | No jurisdiction | UNDETERMINED | — |
| NFPA 13 | Edition referenced by the adopted building code | No jurisdiction | UNDETERMINED | — |

- Local amendments: unknown.
- Permit date: unknown.
- Code family: unknown. Mechanical candidates are listed for both families where they differ.

## 3. Assumptions and unknowns

- U1: Jurisdiction and code family. All rows depend on it.
- U2: Battery chemistry. It changes the governing rule for row 5.
- U3: Fire rating of the battery room wall. Row 4 depends on it.

## 4. Citation matrix

| ID | Original text | Extracted requirement | Assumption | Standard / edition | Section / table | Paraphrase | Citation status | Governing status | Source | Value check | Notes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | "…AS LOW AS PRACTICAL, ABOVE THE BATTERY RACKS" | Transfer duct height | — | — | — | Designer's airflow-path decision | NOT FOUND — design intent | — | — | N/A | — |
| 2 | "…BASIS OF DESIGN PER SPECIFICATION" | Damper product | — | — | — | Basis-of-design product | NOT FOUND — manufacturer | — | — | N/A | — |
| 3 | "…CLOSED UP TO 0.12" W.G…" | Damper opening setpoint | — | — | — | Design pressure setpoint | NOT FOUND — design intent | — | — | N/A | — |
| 4 | (implied) transfer duct through battery room wall | Fire damper at a rated-wall penetration | U3 | Candidate: building code, fire-resistance chapter (ICC: IBC Ch. 7) | — (confirm) | Ducts through fire-rated assemblies typically need listed fire dampers unless an exception applies | LIKELY | CANDIDATE | — (hint, not opened) | GAP (provisional) | Candidate only; non-governing until basis is known |
| 5 | (implied) battery room exhaust | Battery room ventilation / explosion control | U2 | Candidate: fire code ESS provisions (ICC: IFC Ch. 12); NFPA 855 | — (confirm) | Lead-acid: exhaust to limit flammable gas. Li-ion: explosion control and test results typically govern instead. | LIKELY | CANDIDATE | — (hint) | N/A | Not split by chemistry in Quick Review |
| 6 | "MECHANICAL CONTRACTOR FURNISHES HOA … ELECTRICAL CONTRACTOR INSTALLS" | Furnish/install split | — | — | — | Contract responsibility | NOT FOUND — contract scope | — | — | N/A | An HOA "OFF" position on a code-required exhaust may defeat required operation (see F2) |
| 7 | "HOA IS NOT THE LOCAL DISCONNECT" | Disconnect separate from the controller selector | — | Candidate: NEC Art. 430, disconnecting-means part | — (confirm) | Motor disconnect must be a listed disconnect type; a selector switch is not one | LIKELY | CANDIDATE | — (hint) | MATCHES (provisional) | — |
| 8 | "…FAN DISCONNECT IN THE MECHANICAL VESTIBULE" | Disconnect location | — | Candidate: NEC Art. 430 | — (confirm) | Disconnect typically must be within sight of the motor, or a lockable alternative where permitted | LIKELY | CANDIDATE | — (memory) | AMBIGUOUS (provisional) | Consistent with the likely rule only if the vestibule is within sight of the fan |
| 9 | "UNIT HEATER TO BE RUNNING BEFORE THE SPRINKLER SYSTEM IS FILLED" | Construction sequencing | — | — | — | Sequencing instruction | NOT FOUND — contract scope | — | — | N/A | — |
| 10 | (implied) freeze protection of wet sprinkler piping | Minimum temperature around wet piping | — | Candidate: NFPA 13 | — (confirm) | Wet piping kept above freezing, or protected by an alternative method | LIKELY | CANDIDATE | — (hint) | N/A | — |

## 5. Flags

| # | Consequence if true | Evidence | Governing | Rows | Issue | Suggested action | Based on |
|---|---|---|---|---|---|---|---|
| F1 | Critical | Likely | CANDIDATE | 4 | The transfer duct may pass through a rated battery room wall with no fire damper shown. | Potential Critical issue — confirm the jurisdiction, the battery room wall rating, the adopted building-code damper section and its exceptions before revising the design. If confirmed, a listed fire damper (or fire/smoke damper) would be needed. | Building code fire-resistance chapter (confirm) |
| F2 | Major | Likely | CANDIDATE | 5, 6 | An HOA "OFF" position may defeat required battery-room exhaust operation and supervision. | Potential Major issue — confirm the adopted fire-code ESS ventilation provisions and the battery chemistry before revising controls. | Fire code ESS provisions (confirm) |
| F3 | Major | — | — | All | The basis is undetermined, so no citation can be governing. | Provide the city and state, or the code-basis sheet. | — |
| F4 | Minor | Likely | CANDIDATE | 8 | The disconnect wording may not ensure "within sight of the motor". | Potential Minor issue — confirm the adopted NEC edition and section before rewording. | NEC Art. 430 (confirm) |

## 6. To Confirm

| # | Document and edition | Sections | Why | Where to read |
|---|---|---|---|---|
| C0 | Project code basis | — | Basis undetermined | Project code-basis sheet, or the AHJ |
| C1 | Adopted building code | Duct penetrations and fire dampers | Row 4 | Publisher viewer or AHJ |
| C2 | Adopted fire code; NFPA 855 | ESS ventilation and explosion control | Row 5 | Publisher viewer |
| C3 | Adopted NEC edition | Art. 430 disconnecting means | Rows 7, 8 | NFPA free access |
| C4 | NFPA 13 (referenced edition) | Freeze protection | Row 10 | NFPA free access |

## 7. Sources consulted

| ID | Title | URL or file | Location | Type | Accessed | Result |
|---|---|---|---|---|---|---|
| — | None opened (Quick Review) | — | — | — | 2026-11-27 | Candidates from catalog hints and memory only |

## 8. Limitation

This report identifies likely code sources and flags apparent discrepancies. It does not certify compliance. `LIKELY` citations and provisional value checks must be confirmed in the adopted code before use. The Engineer of Record and the AHJ determine applicability.
