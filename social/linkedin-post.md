# LinkedIn post (draft)

Built a Claude skill that turns MEP drawing notes into auditable code citations.

The problem: a wrong section number is worse than no answer. General AI tools will happily invent "IMC 607.4.2."

So I wrote the skill to behave like a careful reviewer:

• Pins the adopted edition first. Example: Ohio's mechanical code is the 2021 IMC (with Ch. 11 from the 2024 IMC), amended through Oct 2025, read from the state's own rule PDFs.
• Splits each keynote into atomic requirements: code vs. design intent vs. manufacturer vs. contract scope.
• Marks a citation VERIFIED only if it read the clause in the publisher's own text. Anything else is LIKELY (confirm).
• Checks the note against the clause: MATCHES / STRICTER / GAP / CONFLICT.
• Flags implied life-safety items the note never mentions.

Demo run on four fictional HVAC keynotes: 16 requirements, 12 citations verified against ICC text. It caught a "door undercut for transfer air" note that didn't exclude corridor or fire-rated doors (IMC 601.2 / 607.5).

It's a research and citation aid, not a compliance stamp. The engineer of record and the AHJ still decide. But it turns an hour of hunting for the right section into minutes, with a source trail you can audit.

Repo: [link]
Video walkthrough: [link]

#MEP #HVAC #BuildingCodes #AI #ClaudeCode #MechanicalEngineering
