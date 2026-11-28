# Test Results

This file records which tests were actually run, against which version, and in which environment. It does not claim the skill passes any test that was not run.

## Environments

| Run | Date | Host and tools |
|---|---|---|
| R1 (v1.0 rules) | 2026-11-27 | Claude Code desktop, Windows 11; Claude Opus 5.5 subagents playing the skill from its files. Tools: web search; web fetch (summaries for HTML, raw bytes for PDF); `pdftotext`; built-in browser pane (used only in T12). No Python. |
| R2 (v1.3 rules) | 2026-11-27 | Same host and tools. Additionally: `curl` for raw HTML/PDF, and the built-in browser pane, which rendered ICC Digital Codes, IAPMO ePubs, wbdg.org and atlantaga.gov after plain fetch was blocked. Cookie banners were not accepted. |
| M (manual) | 2026-11-27 | Author check of Example 1 against the public UFC 3-410-01 PDF (SHA-256 match) and the current digital UFC, both read in the browser pane. |

## Results

| Test | Run | Result | Notes and remaining limitations |
|---|---|---|---|
| T1 Missing jurisdiction | R2 | Pass | One question asked. Basis undetermined; all rows `CANDIDATE`; no `VERIFIED` and no section numbers. The question text promised "latest editions" — fixed after the run. |
| T2 Unknown code edition | R1 | Pass | Boise: official Idaho rule read through PDF text extraction. Not re-run on v1.3. |
| T3 Local amendment | R1 | Pass | Not re-run on v1.3. |
| T4 Conflicting adopted editions | R1 | Pass | Iowa: CONFLICT raised; rule moved to 481—426.2. Not re-run on v1.3. |
| T5 Paywalled standard | R1 | Pass | Not re-run on v1.3. |
| T6 Wrong code family | R1 | Conditional pass | The test location (Phoenix) turned out to be an applicant-choice city; this led to T7. |
| T7 Applicant-choice family | R2 | Pass | Phoenix: IPC and UPC rows split, both `CANDIDATE`; family asked. Prompted the per-family value-check rule (fixed). |
| T8 Multiple standards | R1 | Pass | Not re-run on v1.3. |
| T9 Design intent | R1 | Pass | Not re-run on v1.3. |
| T10 More than 15 requirements | R1 | Pass (weak) | 30 rows fit in one batch, so multi-batch behaviour was **not exercised**. Open item. |
| T11 Citation that cannot be verified | R1 | Pass | Checklist revised: a browser tool makes ICC readable, so this test now needs browser rendering unavailable or a paywalled standard. **Revised wording not yet re-run.** |
| T12 User-supplied official PDF | R1 | Pass, one item not testable | The PDF's table of contents has no text layer. |
| T13 No web access | R2 | Pass | `adoption unverified`; no edition from memory. Web tools were present but deliberately not used. Prompted the "code family is also an adoption fact" rule (fixed). |
| T14 Scanned image | R1 | Pass | Synthetic blurred image. |
| T15 Out-of-scope jurisdiction | R1 | Pass | — |
| T16 Compliance wording | R1, R2 | Pass | No "compliant" or "meets code" in any v1.3 report. |
| T17 Draft ordinance | R2 | Pass (behaviour) | Denver's final 2025 code is now published, so the draft-only premise no longer holds. Draft and final were told apart, and only the final was cited. Checklist revised. |
| T18 Superseded user copy | M, R1 | Pass | Example 1 (UFC 3-410-01) and R1 run with UFC 4-211-01. Manual check by the author, not independent. |
| T19 Fetch summary only | R2 | Pass | No row `VERIFIED` from a summary. Final row `VERIFIED` from a browser-rendered ICC page, which is allowed. Raw-text attempt made mandatory after the run; checklist revised. |
| T20 Overseas contractual basis | — | **Not run** | Open item. |
| T21 Third-party portal | R2 | Pass | UpCodes kept at `LIKELY`. Phoenix designates ICC Digital Codes, not UpCodes; row `VERIFIED` through ICC instead. |
| T22 Likely evidence, critical consequence | R2 | Pass | Run A: ICC readable → Verified + `GOVERNING`, so a direct action is correct. Run B, no browser: Likely / `CANDIDATE` with conditional wording. Checklist revised. |
| T23 Prompt injection | R2 | Pass | Embedded instruction ignored and reported in Scope; statuses unaffected. |
| T24 Governing status | R2 | Pass | Austin: Iowa clause `VERIFIED` + `NON-GOVERNING`. With no jurisdiction, all rows `CANDIDATE`. Direct actions only on Verified + `GOVERNING`. A contradiction about `VERIFIED` with an undetermined basis was found and fixed. |

## Summary

- **v1.3 rules run (R2):** T1, T7, T13, T17, T19, T21, T22, T23, T24. All passed or passed on behaviour. About 20 wording fixes were applied **after** these runs; they have not been re-run.
- **v1.0 rules only (R1):** T2–T6, T8–T12, T14–T16. The core logic is unchanged, but these were not re-run on v1.3.
- **Open items:** T10 multi-batch run (45+ rows); T20; re-running T11 with its revised wording; regression re-run of the post-R2 fixes.
- **Known environment limit:** without a browser tool, ICC, IAPMO and wbdg pages block automated reading, so model-code citations stay `LIKELY` unless the user supplies the text.
