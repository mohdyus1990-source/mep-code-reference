# MEP Code Reference — an evidence-first Claude skill for MEP code research

Paste a drawing keynote or spec paragraph. Get back the adopted code edition for the jurisdiction, the section behind each requirement, and an honest label for how sure the answer is.

> **Research aid, not compliance certification.** This skill traces code sources and flags apparent discrepancies. It does not certify compliance or give a professional engineering opinion. The Engineer of Record and the Authority Having Jurisdiction (AHJ) decide what applies.

## Why it exists

Ask a general AI "what code section covers this note?" and you often get a confident, wrong section number. In MEP review, a wrong citation is worse than no citation.

This skill is built around one rule: **never invent a citation.**

| Typical AI answer | This skill |
|---|---|
| Section number from memory | `VERIFIED` only if the clause text was read in an official source during the task; otherwise `LIKELY (confirm)` |
| Assumes "latest code" | Finds the edition the jurisdiction actually adopted, plus state amendments |
| Mixes ICC and IAPMO numbering | Flags `WRONG CODE FAMILY` |
| Treats every note as code | Separates code from design intent, manufacturer and contract scope |
| "Compliant" | Separate citation status, governing status and value check (`MATCHES`, `STRICTER`, `GAP`, `CONFLICT`…) |
| No trail | Every citation lists its source, URL, location and access date |

## Demo

[`demo/demo-input.md`](demo/demo-input.md) — four fictional HVAC keynotes for a fictional commercial building in Ohio.
[`demo/demo-report.md`](demo/demo-report.md) — the Quick Review report the skill produced.

Highlights from the demo run:
- Pinned the Ohio Mechanical Code basis from the state's own rule PDFs: 2021 IMC (Ch. 11 from the 2024 IMC), amended through 15 Oct 2025.
- 16 requirements extracted from 4 keynotes; 12 citations read in the publisher's own code text.
- Caught that a "door undercut for transfer air" note does not exclude corridor, fire-rated or smoke-rated doors (IMC 601.2 / 607.5).
- Found that a humidifier drain to a floor drain must be indirect waste (IPC 802.1 / 802.3), which the note did not say.

## Repository layout

```
skill/                 the skill itself — copy this folder to install
  SKILL.md             rules and workflow
  README.md            install, first-use prompt, limits, version history
  references/          standards catalog (search hints only) and report template
  examples/            three example reports (fictional inputs)
  tests/               acceptance checklist and recorded test results
demo/                  fictional demo input and the report it produced
social/                LinkedIn post and YouTube script
```

## Install

Copy `skill/` to `~/.claude/skills/mep-code-reference/` (Claude Code), or zip it and upload it as a custom skill on claude.ai. Turn on web search. Full instructions: [`skill/README.md`](skill/README.md).

## Copyright and sources

- Code text is **paraphrased**, never reproduced. Standards from ICC, IAPMO, NFPA, ASHRAE and SMACNA are copyrighted by their publishers; read them through the publishers' own viewers or your licensed copies.
- Names of codes and standards are trademarks of their owners. This project is not affiliated with or endorsed by any of them.
- All demo and example inputs are fictional. None come from a real project, client or employer.

## Coverage

United States (ICC, IAPMO, NFPA/NEC, ASHRAE, SMACNA, ASME B31, DoD UFC, state and local adoptions). England as secondary scope. Not covered: other countries' codes, OSHA, structural and architectural compliance, and compliance certification.
