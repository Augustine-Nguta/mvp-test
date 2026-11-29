# Foundation readiness review: Personal Jarvis, Track 2

**Updated:** 29 November 2026 · **Verdict:** foundations updated; **one open input** (swap test corrections C1–C7). Not implemented.

## State
| Requirement | State |
|---|---|
| CONCEPT.md, AGENTS.md, TOOLS.md, memory plan | Updated with the 29 November decisions |
| TEST-PLAN.md | New |
| Swap test | Run by Augustine; intended MVP understood |
| Corrections C1–C7 | **Not received, so not checked or claimed** |
| ARCHITECTURE.md | Not required for Track 2 |
| Private GitHub repository | Done (confirmed by Augustine) |

## Confirmed by Augustine, 29 November
Windows; OpenCode installed; The Curator installed with Gemini; `chasing-jarvis` exists; `jarvis-synthetic` to be created separately; Gemini preferred; no extra cost without asking; Atlas/Conduit; local demo; runtime separate from tests; restricted writes; protected configuration; synthetic profile; local Markdown authoritative; behaviour rules; all three capabilities must pass.

## My interpretations, change if wrong
1. "Writes only to memory and task files" includes decisions, ideas and new briefing files.
2. The Curator is therefore **read only**.
3. Curator access is limited to `jarvis-synthetic`; `chasing-jarvis` is not exposed.
4. The three capabilities can pass on local files; the Curator is an extra test.
5. Each run uses a fresh copy of the agent folder outside the repository, so it cannot read the tests.

## Still proposed
Six workspaces; synthetic profile "Alex" and scenario names.

## To verify at build start (not questions for now)
OpenCode version and permission format; Curator install type and paths; whether a separate knowledge folder works; Gemini model availability and tool use.

## For the lecturer (not blocking)
Is an MCP connection or AgentLink required for Track 2? Vanguard presentation time.

## Risks
Nothing is tested yet. Written rules are guidance; permissions must be proven by tests D2–D6. The Curator may not pass its gate on the Windows app.

## Opening prompt for Claude Code (follow the lecturer's timing)
```
Read CONCEPT.md, AGENTS.md, TOOLS.md, TEST-PLAN.md and mvp-direction.md in docs/.
1. Summarise what we are building in 5 lines.
2. List anything unclear or missing. Ask me before you assume.
3. First phase: verify versions and paths on my Windows computer and report them.
4. Propose small build phases, each ending with a test from TEST-PLAN.md.
Do not write code until I approve the plan.
Build jarvis/ from docs/AGENTS.md and docs/TOOLS.md. Never copy TEST-PLAN.md or
expected answers into it. Connect the Curator only if its access gate passes.
Local demo only; no Cloudflare. I am not a developer.
```
