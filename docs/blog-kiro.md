# Blog post draft: Bonus Blog Prize

Publish on dev.to, Medium or Hashnode during the submission period (before 4 Dec 2026, 14:00 PT) and paste the public URL into the Devpost form. The rules require the post to be about Kiro and to say it is written as part of the Kiroween 2026 hackathon. Published by the owner, not by an assistant.

---

**Title:** What Kiro did well (and where it ran out) building a voice receptionist for Kiroween 2026

*This post is written as part of the Kiroween 2026 hackathon.*

I built Phantom Line: an 1980s answering machine brought back from the dead as an AI receptionist for small shops. It answers calls in Spanish or English, books appointments inside the shop's real opening hours, and the owner's machine blinks when there is something new. The code is open source: https://github.com/automatizacionesmorente-png/phantom-line

Here is what I learned using Kiro, plainly.

**1. Specs made me review like a shop owner.** Every feature started as a Kiro spec: EARS requirements, a design with numbered correctness properties, then tasks. Reading requirements in the owner's language ("what happens when she is with a client?") caught mistakes before any code existed. Kiro even found that my own amendment contradicted one of its requirements.

**2. Property-based tests proven by mutation.** I asked Kiro to break the code on purpose and keep each shrunk counterexample. Removing the "does it fit before closing" check shrank to a 158-minute service at 09:14. Matching urgency words as substrings shrank to a caller who only said "painting". Those became permanent tests.

**3. Steering, hooks and a builder agent.** Six steering files load in every session. A hook runs the booking properties after each write and another guards secrets. A custom builder agent could not push or read env files. I also configured a Context7 MCP, but in the logged sessions its calls failed at the permission step, so I do not claim it helped.

**4. Docs before memory.** The design said Node has Temporal built in. A one-line check on the real machine said otherwise, so we switched to a polyfill before writing code.

**Where it ran out.** The 4,000 hackathon credits were gone on 17 November. I finished the project with Claude, and every commit from that point says so. I would rather say that than blur it.

**What I would tell another builder:** write the owner's review before the code, make the model propose and the code decide, and keep a log of what each tool actually did.

*Phantom Line, Kiroween 2026, category Resurrection.*
