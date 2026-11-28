# LinkedIn post

If you've ever asked ChatGPT or Claude "which code section covers this?", you've probably had this happen.

You get a clean, confident answer. IMC 607.4.2. Sounds right. Then you open the code and the section either says something else or doesn't exist at all.

In MEP review, that's worse than no answer. A wrong citation in a review comment or an RFI response costs time and credibility.

So I built a Claude skill that's allowed to say "I'm not sure."

It works the way I'd want a careful junior engineer to work:

→ First it checks which code edition the jurisdiction actually adopted, not just "the latest". (Ohio, for example, is the 2021 IMC with state amendments from Oct 2025.)
→ It splits each keynote into separate requirements, and keeps design intent and manufacturer items apart from code.
→ It only calls a citation VERIFIED if it actually read the clause in the publisher's own text. Anything else is LIKELY, with a note to confirm.

I tested it on a few made-up HVAC keynotes. One of them was a plain "undercut doors for transfer air." It flagged that the note doesn't exclude corridor or fire-rated doors, which is exactly what a reviewer would mark up (IMC 601.2 and 607.5).

To be clear, it's not a compliance checker and it doesn't replace engineering judgement. The engineer of record and the AHJ still decide. It just gets you to the right clause faster and leaves a trail you can check.

It's free and open on GitHub (link in the comments). If you do code review day to day, I'd really like to hear where it gets things wrong.

#MEP #HVAC #BuildingCodes #MechanicalEngineering #AI

---

**First comment:** https://github.com/mohdyus1990-source/mep-code-reference
