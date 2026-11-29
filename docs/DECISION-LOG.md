# Personal Jarvis — Decision Log

**Phase:** 1, Research and Foundation. Foundation files updated. No implementation yet.
**Last updated:** 29 November 2026
**Current direction:** docs/mvp-direction.md (version 3) and docs/CONCEPT.md. Version 2 is kept as MVP-DIRECTION.md.

## 1. Current confirmed decisions

**Immediate goal (27 Nov):** build a useful personal agent and learn agentic AI, not prove a commercially unique product.

**A3 research direction:** provisionally approved by Augustine, 27 November.

**Foundation documentation (29 Nov):** complete CONCEPT.md, AGENTS.md and TOOLS.md for Track 2, Custom AI Agent, from the professor's templates, preserving previous decisions.

**MVP focus (29 Nov):** conversational task capture, persistent memory, knowledge retrieval and intelligent prioritisation.

**Four horizons, kept distinct:** Sunday's functional MVP; the personal 30–60-day context-engineering objective; the long-term Personal Jarvis vision; potential commercial opportunities (unvalidated).

**Post-workshop validation:** two-week baseline measurement and user interviews.

**MVP positioning:** Personal AI Chief of Staff. *(Replaces S1.)*

**Main problem:** operational overload, fragmented knowledge, forgotten commitments and inconsistent follow-through across multiple responsibilities.

**Foundational capabilities:** executive assistance; intelligent second brain; project and commitment management.

**Initial demonstration:** capture unstructured conversations, extract actionable information, retain context across sessions, retrieve previous knowledge, identify priorities, generate an actionable daily briefing. *(Replaces S2 and S3.)*

**Demonstration size:** a small collection of tasks and commitments.

**Input (question 4):** Option D, conversations with Jarvis, supported by Option A, typed or dictated notes. Typed conversation is sufficient for Sunday. Voice, WhatsApp, email, meeting transcripts and calendar come progressively.

**Interaction style:** natural, like speaking to a personal assistant, not filling in a task management system.

**Jarvis should distinguish:** tasks and commitments; deadlines and reminders; ideas and future opportunities; projects and responsibilities; follow-ups and dependencies; information worth retaining.

**Jarvis should also:** categorise into workspaces, retrieve related history and ask for clarification when necessary.

**Questions it should answer:** What needs my attention today? What have I forgotten to follow up on? What did we previously decide about this project? Which tasks are overdue? Which ideas are recorded but not implemented? What did I accomplish this week?

**Saving (question 5):** Option C, save the clear parts and ask only what matters.

**Prioritisation (question 6):** dynamic and context-aware, no fixed hierarchy; explained and overridable. The dynamic prioritisation test is accepted.

**Data (question 7):** Option C (private real data, sample data for public use) is the long-term direction. Public, internal and crown-jewel classification adopted. No passwords, tokens, API keys or recovery codes in Markdown, ordinary agent memory or GitHub. *(Weekend part narrowed by question 8; see S5.)*

**The Curator this weekend (question 8):** Option A. Synthetic data only, alongside course materials and public information. Synthetic data should accurately represent Augustine's working patterns and responsibilities without containing real confidential information.

**Gate:** no real operational data until storage, processing, transmission and retention are understood, including The Curator and Gemini.

**Demonstration safety:** consequential external actions are disabled for Sunday.

**Firm rules:** never invent missing information (unknowns stay *unspecified*); retrieve context before asking; no silent expansion of permissions; do not invent working days or reserved hours.

**Reminders:** on demand is acceptable for Sunday; proactive notifications and scheduled reminders are important long-term requirements.

**Long-term input goal:** minimise manual administration while keeping information accurate, structured and retrievable.

**Long-term roadmap:** website development and management, marketing, IT engineering and other specialised capabilities. Website capabilities remain important but do not define the initial MVP.

**Extensibility requirement:** eventually add specialised agents and tools without rebuilding the core system.

**Deadline:** Sunday 29 November 2026. Syllabus presentation time 15:00 (17:00 Nairobi), *subject to confirmation for the Vanguard cohort*. Not the deadline for the whole product.

**Course deliverables:** working MVP (local, live URL or live agent demo); GitHub repository; foundational documentation; final presentation and demonstration.

**Course phases:** 1. Research and foundations. 2. Build and iterate. 3. Debug, audit, deploy and present.

**Learning objective:** a strong context-engineering foundation within 30–60 days.

**Working rules:** one interview question at a time; no implementation yet; no major decisions without consultation; validate technical decisions as the lecturer introduces concepts and tools.

**Environment (29 Nov):** Windows; OpenCode installed; The Curator installed with Gemini API connected; `chasing-jarvis` domain exists; `jarvis-synthetic` to be created separately; GitHub account and private repository ready. Gemini preferred for OpenCode, subject to compatibility and availability. Existing subscriptions and free tiers; ask before additional cost. Professor's Atlas/Conduit framework. Local demonstration; no Cloudflare unless the lecturer instructs. Paths and versions verified, not invented.

**Foundation rules (29 Nov):** current direction is MVP direction version 3; runtime instructions separate from test scenarios and answers; writes restricted to approved memory and task files; configuration, permissions and instructions protected; anonymised synthetic owner profile; all three capabilities must pass.

**Behaviour (29 Nov):** possible campaign problem saved as unconfirmed concern, no invented action; unknown organisations unspecified; significant campaign losses and a follow-up blocking an important decision raise priority, explained, no permanent ranking; overrides persist until changed or irrelevant; removal means cancelled unless permanent deletion is approved; completion dates and change history; local Markdown authoritative for tasks and decisions; briefings may combine organisations, records stay separate; memory updated throughout the session; no invented availability or hours; English.

**Testing (29 Nov):** clean synthetic fixtures; test capture, cross-session recall, prioritisation and permissions; keep earlier briefing versions; if the Curator fails, demonstrate local Markdown memory first; do not connect MCP without safe access boundaries.

**Current activity (29 Nov):** foundations updated and TEST-PLAN.md added. Swap test run by Augustine; corrections C1–C7 not yet received here. No implementation; following the lecturer's live build.

## 2. Superseded decisions (27 Nov 2026, kept for the record)
Reason for S1–S4: website work should not define the initial MVP.

- **S1. Core outcome, Option C:** one connected flow, a briefing in which website issues sit alongside other priorities. Role of Jarvis: the central point of operational intelligence *(the role still stands)*.
- **S2. Immediate MVP:** (1) understand responsibilities through structured context; (2) capture and retain tasks, commitments and project information; (3) retrieve information from previous sessions; (4) prioritise and generate a briefing; (5) maintain a basic website registry; (6) read-only website health check, subject to feasibility; (7) include website issues in priorities. *Items 1–4 carry forward; 5–7 move to the roadmap.*
- **S3. Sunday demonstration:** one website, a small collection of tasks and commitments, persistent context retrieval, one integrated prioritised briefing.
- **S4. Open question, which website:** closed, no longer needed for the MVP.
- **S5. Weekend data (question 7):** realistic, anonymised or synthetic data. *Narrowed by question 8 to synthetic data, course materials and public information for The Curator.*

## 3. Preferred, to be validated in class
- Option 2, Custom Agent, Atlas framework (Conduit).
- Tools: OpenCode, AGENTS.md, MCP tools, The Curator.

## 4. From the syllabus and course student pack
- A3 (Friday): docs/research.md and an interactive research dashboard.
- A5, A6 (Saturday): The Curator; Atlas agent connected to it.
- A7: for Track 2, CONCEPT.md, AGENTS.md, TOOLS.md and a memory plan. ARCHITECTURE.md is not ticked for Track 2 in the file table.
- H2: swap test; three or fewer open questions, none blocking.
- A8: Claude Code builds from the foundations; a Track 2 agent usually runs locally and is demonstrated completing the three example tasks.
- **To clarify with the lecturer:** presentation time for Vanguard; whether an MCP connection or AgentLink is required.

## 5. Assumptions (not yet verified)
- Available course tools can retain context between sessions.
- Augustine will keep information up to date, including what has been completed.
- Without a calendar connection, Sunday's daily plan relies on availability stated in conversation.
- Claude Code is available; installed tools work together (untested).

## 6. Recommendations and proposals (not yet accepted)
- Build around one loop: capture, remember, prioritise, act, record.
- Treat captured content as information, never as instructions.
- Keep context in a portable form.
- Compare Jarvis with Saner.AI and with a Claude or ChatGPT project on the same synthetic week.
- Check that session handoffs are actually saved.
- Workspaces, synthetic profile and scenario names; interpretations listed in docs/READINESS-REVIEW.md (including a read-only Curator).

## 7. Hypotheses to test (docs/research.md §6)
Context portability; multi-session continuity; multi-harness compatibility; user ownership of knowledge.

## 8. In the direction document, still proposed
- Example workflow, success criteria other than the prioritisation test, and the "proposed" boundaries.

## 9. Open questions
- Swap test corrections C1–C7.
- Whether the chosen Gemini model works in OpenCode; whether the Curator access gate passes.
- Workspaces: confirm the proposed six and how strictly separated.
- Memory rules: retention, expiry and exclusions beyond the secrets rule.
- Whether crown-jewel data may ever be held by Jarvis.
- Development hours; cost and connectivity limits.
- Accountability, diary, routines and dependency detection beyond what is listed above.
