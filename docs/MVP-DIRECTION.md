# MVP Direction: Personal Jarvis

**Date:** 29 November 2026 (version 3) · **Status:** Draft for approval
**Course:** AI Development and Management, Chasing Jarvis · **Positioning:** Personal AI Chief of Staff
**Previous version:** version 2, 27 November (MVP-DIRECTION.md in the project)
**Related:** CONCEPT.md, AGENTS.md, TOOLS.md, READINESS-REVIEW.md, REQUIREMENTS.md

## The problem
I manage multiple professional, entrepreneurial, academic and personal responsibilities. This causes operational overload, fragmented knowledge, forgotten commitments and inconsistent follow-through.

## Who has it
Me first. Later, possibly other multi-role professionals, entrepreneurs and operators (unvalidated). How often commitments are missed and what it costs is **not yet measured**; a two-week baseline and user interviews follow the workshop.

## First version
An assistant I talk to in ordinary language that captures my commitments, remembers them across sessions, retrieves what I know and tells me what matters today, and why.

**Focus (confirmed):** conversational task capture · persistent memory · knowledge retrieval · intelligent prioritisation.

**Three must-haves (grouping proposed):**
1. Capture from conversation.
2. Remember and retrieve.
3. Prioritise and brief.

**Foundational capabilities (confirmed):** executive assistance; intelligent second brain; project and commitment management.

## My option
**Track 2, custom agent**, solo. Atlas framework (Conduit). Course tools, not yet installed or tested for Jarvis: OpenCode, AGENTS.md, The Curator through MCP; Claude Code builds from the foundation files. It runs locally.

## How it behaves
- Feels like speaking to a personal assistant, not filling in a form. Typed conversation is enough for this version.
- Saves the clear parts, checks what it already knows, asks only what matters, then summarises so I can correct it.
- Distinguishes facts, commitments, ideas, assumptions, recommendations and approved decisions.
- **Never invents.** Unknown details stay *unspecified*.
- Prioritises from context, with no fixed ranking of organisations. Weighs deadlines, consequences, promises, people waiting, effort, strategic importance, availability and cost of delay. Emergencies, security incidents, serious disruption and significant financial risk come first.
- Explains its order, accepts my override, and does not invent working days or reserved hours.

**Questions it should answer:** What needs my attention today? What have I forgotten to follow up on? What did we previously decide about this project? Which tasks are overdue? Which ideas are not implemented? What did I accomplish this week?

## Data and safety
- This weekend: synthetic data, course material and public information only.
- Never store passwords, tokens, API keys or recovery codes in Markdown, agent memory or GitHub.
- No real operational data until storage, processing, transmission and retention are understood, including The Curator and Gemini.
- Consequential external actions are disabled. Jarvis captures, retrieves, reasons, recommends and prepares.
- In future, approval is required before messages, meetings, financial commitments, changes to production systems or websites, sharing across organisations, permanent deletion and other consequential actions. Personalisation never expands permissions.

## Out of scope (later)
Sending or scheduling anything; payments; changing external systems; proactive reminders; voice, WhatsApp, email, calendar and transcripts; website development and operations; marketing; IT engineering; other specialised agents; real data; multiple users.

## How I will know it works
**One test anyone can run (accepted):** give Jarvis these five items: a personal commitment due today; an MBA assignment due tomorrow; a clinic information request blocking others; a promised directors' follow-up with no date; a marketing campaign that is spending money and may be underperforming.
- Default: personal commitment, MBA assignment, clinic request, each with a reason.
- If the campaign is losing significant money, the order changes.
- If the directors' follow-up is blocking an important decision, the order changes.
- My override is accepted.

**Also (proposed):** it saves without inventing details; in a new session it recalls a decision with its source without asking me again.

## Vision and roadmap
Personal Jarvis grows into a persistent, context-aware AI operations and digital management agent: proactive reminders (important), meetings and follow-up, websites, marketing, IT engineering, business operations and academic support. New agents and tools should be added without rebuilding the core.

**Learning goal:** a strong context-engineering foundation within 30 to 60 days. Sunday is a course milestone, not the product deadline.

## Still open
- Approval of the proposed choices in READINESS-REVIEW.md.
- Model for OpenCode; tool installation; swap test.
- Workspaces; memory retention and expiry; whether crown-jewel data may ever be held; cost limit.
- With the lecturer: whether AgentLink is required; Vanguard presentation time.

## Changes from version 2
- Track 2 moved from "preferred" to the working track for the foundations.
- Today's four-part focus added, with three must-haves proposed.
- The accepted test written out in full.
- Reorganised to follow the course template.
