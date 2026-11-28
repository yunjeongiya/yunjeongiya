## Yunjeong Lee

**Technical Product Owner · Education Operations · AI-Enabled Product Delivery**

[![Blog](https://img.shields.io/badge/Blog-yunjeongiya.github.io-blue?style=flat-square)](https://yunjeongiya.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yunjeongiya-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/yunjeongiya/)
[![Gmail](https://img.shields.io/badge/Gmail-yunjeongiya-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:yunjeongiya@gmail.com)

I turn real operating scenarios into product rules and working software. After years of teaching and learning support in education, I now run the product side of an education operations platform: deciding what to build, directing AI-assisted implementation, verifying the result with the people who use it, and keeping it running.

---

### Now: CheckUS

An education operations platform in daily use at 5 campuses with 5,000+ registered accounts. It spans a Spring Boot server, teacher web, teacher and student mobile apps, an Android kiosk with face recognition, and a call-counseling Android app (call recording, transcription, summary).

Priorities are agreed with on-site staff. I define requirements and policies, direct Claude Code to implement them, review and verify the results, and follow up on field feedback. Claude Code writes the code; my contribution is the product judgment and the delivery process around it.

**Work hub: an approval-gated pipeline I designed for the whole team.** Staff submit requests as cards (3,200+ since March 2026, over 90% verified complete). Each card moves through plan, implementation, independent AI review, merge, release, and user verification. Agents handle the repeatable steps; people approve the decisions that matter, and risky actions such as production SQL or admin commands run only after an explicit human approval.

Examples of product decisions:
- Separating actual enrollment status from planned enrollment and withdrawal, and carrying that distinction into filters and reports.
- Distinguishing real refunds from refund records, with guidance when an automatic refund is not possible.
- Scoping counseling transcription and AI-generated documents around teacher workflows, with real-session evaluation of speaker separation and domain vocabulary.
- Defining attendance rules that separate scans, entries, and exits for different kiosk placements.

**Environment:** `Spring Boot` `React` `TypeScript` `Kotlin` `MySQL` `Docker` `AWS` `GitHub Actions` `Sentry` `Claude Code`

---

### Open source

- [claude-swap](https://github.com/yunjeongiya/claude-swap): switch between multiple Claude Code accounts with automatic rate-limit rotation and a usage dashboard
- [claude-manual-skill](https://github.com/yunjeongiya/claude-manual-skill): generate an end-user manual from a running app (Playwright screenshots and source analysis)
- [claude-code-workflow-kit](https://github.com/yunjeongiya/claude-code-workflow-kit): feature tracking, requirements, and commit automation for Claude Code
- [zclean](https://github.com/yunjeongiya/zclean): clean up zombie processes left by AI coding tools
- [notion-bulk-export](https://github.com/yunjeongiya/notion-bulk-export): fast bulk Notion export with asyncio

### Writing

100+ posts on product decisions, operational failures, and what actually works when building with AI agents: [yunjeongiya.github.io](https://yunjeongiya.github.io). Recent topics: why AI patches the surface instead of questioning the layer, dead code misleading AI agents, why a socket is not a queue, and what 25,000 of my own instructions to an AI taught me.

---

### Earlier work

- **UNIFEST:** server and web developer for a university festival platform used at 6+ universities.
  - 754 active users during a single festival, ranked #165 on the iOS App Store (Lifestyle).
  - Reduced per-session API calls from N to 1 by redesigning FCM token management with Redis.
- **KUIT (Konkuk Univ. IT club):** server track lead, then president in fall 2024; taught authentication, database design, and REST APIs, reviewed assignments, and organized hackathons and demo days.

### Education

- **Konkuk University:** B.S. Computer Science (GPA 4.22/4.5), all graduation requirements completed
- **California State University, Sacramento:** exchange student, 2023
- English (TOEFL 97, OPIc AL) · Portuguese · Korean (native)

---

### Let's talk

I'm looking to connect with other developers and product people, especially anyone building with AI coding agents or running operations software for a real business. I'm open to coffee chats, and exploring talks and workshops. Reach me on LinkedIn or by email.
