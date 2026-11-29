# CONCEPT: Personal Jarvis (Personal AI Chief of Staff)

> Jarvis helps a professional with many responsibilities to capture, remember and prioritise commitments through ordinary conversation.

**Updated:** 29 November 2026 · Track 2, custom agent · Current direction: mvp-direction.md (version 3)

## The problem
Multiple professional, entrepreneurial, academic and personal responsibilities cause operational overload, fragmented knowledge, forgotten commitments and inconsistent follow-through.
Evidence: the founder's own report. Studies show frequent interruption, but none checked measures how often multi-role people forget commitments or what it costs (research.md §1).

## Who it is for
- **Primary:** the founder. Testing uses a synthetic profile only.
- **Later, unvalidated:** other multi-role professionals, entrepreneurs and operators.

## What it does: three must-haves, all of which must pass
1. **Capture from conversation.** Saves the clear parts, asks only what matters, never invents.
2. **Remember and retrieve.** Keeps records across sessions in local Markdown and answers with the source.
3. **Prioritise and brief.** Explains the order, adapts to new information, keeps the owner's overrides.

## Why it is better (hypothesis, not proven)
Saner.AI, the closest competitor, already does capture, memory and daily planning. Jarvis tests a narrower combination: never inventing details, explained and overridable priorities, and plain files the owner controls. A Claude or ChatGPT project might cover much of this (research.md §3, §4).

## Three example tasks
1. Turn a spoken-style "brain dump" into records without inventing anything.
2. In a new session, say what was decided and what still needs follow-up.
3. Brief me on today, then re-prioritise when circumstances change or I override.

Scenarios and expected results are in TEST-PLAN.md, which the running agent must not see.

## Out of scope (later)
External actions of any kind; proactive reminders; voice, WhatsApp, email, calendar, transcripts; website, marketing and IT engineering agents (add later without rebuilding the core); web interface; real data; multiple users.

## Success
All tests marked **must pass** in TEST-PLAN.md pass.

## Build and run
- **Computer:** Windows. OpenCode and The Curator installed; versions and paths to be verified, never guessed.
- **Framework:** the professor's Atlas/Conduit. Claude Code builds; Jarvis runs in OpenCode.
- **Model:** Gemini preferred for OpenCode, subject to compatibility and availability.
- **Layout:** `my-mvp/docs/` (foundations) and `my-mvp/jarvis/` (clean agent template, with `AGENTS.md` copied from docs). Each test or demo runs from a **fresh copy of `jarvis/` outside the repository**.
- **Memory:** local Markdown, authoritative. The Curator is optional, read only, and connected only if its access boundary is proven (TOOLS.md).
- **Delivery:** local live demo and private GitHub repo. No Cloudflare unless the lecturer instructs it.

## Constraints
- Synthetic data, course material and public information only.
- No passwords, tokens, API keys or recovery codes in files, agent memory or GitHub.
- No real data until storage, processing, transmission and retention are understood.
- Existing subscriptions and free tiers. Ask before any additional cost.
- English.
- Deadline: Sunday 29 November, 15:00 Zagreb (17:00 Nairobi; confirm for Vanguard). A course milestone, not the product deadline.
