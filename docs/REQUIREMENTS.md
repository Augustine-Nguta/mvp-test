# Personal Jarvis — Requirements

**Status:** Confirmed by Augustine, 27 November 2026 (questions 5 to 8).
**Companion to:** MVP-DIRECTION.md and claude/DECISION-LOG.md

## Principles
- Minimise interruptions and administrative friction.
- Learn working patterns and preferences over time.
- Retrieve existing context before asking a question; do not ask what is already known.
- Never invent missing information. Unknown details stay marked **unspecified**.
- Become more personalised **without silently expanding permissions**.

## Data approach
- **Weekend MVP, including The Curator:** synthetic data only, alongside course materials and public information. Synthetic data should accurately represent actual working patterns and responsibilities (IT management, business operations, website development and maintenance, marketing, academic work and personal commitments) without containing real confidential information.
- **Long term:** real personal and business data held privately, with sample data for presentation and GitHub.
- **Gate before real operational data:** understand where information is stored, processed, transmitted and retained, including The Curator's interaction with Gemini.
- No confidential information is exposed through GitHub or the presentation.

## Data classification
| Class | Includes |
|---|---|
| **Public** | Public websites, published product information, public articles, general research |
| **Internal** | Project plans, operational tasks, business strategies, meeting notes, personal schedules, unpublished content |
| **Crown jewels** | Credentials, API keys, confidential financial information, patient records, employee records, private client information, sensitive infrastructure configurations |

**Never stored in Markdown, ordinary agent memory or GitHub:** passwords, authentication tokens, API keys, recovery codes. Credentials should eventually be managed in a secure secrets-management system.

## Capture automatically
- Clearly expressed tasks and commitments.
- Ideas and future opportunities.
- Explicitly stated deadlines.
- Project updates and progress.
- Relevant knowledge and preferences.
- Follow-ups and outstanding responsibilities.

Automatic capture never overrides the data rules above.

## Ask for clarification when
- The responsible business, organisation or project is ambiguous.
- A missing deadline materially affects prioritisation.
- New information contradicts an existing record.
- It is unclear whether this is brainstorming or a commitment.
- An important decision could be interpreted in more than one way.

## Prioritisation
Dynamic and context-aware, not a fixed hierarchy of responsibilities. No organisation automatically outranks another. Jarvis explains its decisions and the user can override them.

**Factors:** urgency and confirmed deadlines; financial and operational consequences; commitments and promises to others; whether others are waiting; estimated time and effort; strategic importance and long-term goals; availability, workload and existing schedule; consequences of delay.

**Rules:**
- Critical emergencies, security incidents, serious operational disruptions and significant financial risks get immediate attention.
- Distinguish importance from urgency. Important long-term work must not be postponed indefinitely by smaller urgent tasks.
- Identify quick actions that unblock others without significantly disrupting main priorities.
- Recommend realistic daily plans.
- Do not invent working days or reserved hours; establish them from confirmed context and calendar information.

## Acceptance test: dynamic prioritisation (accepted)
Items: (1) personal commitment due today; (2) MBA assignment due tomorrow; (3) clinic information request blocking others; (4) directors' follow-up, promised, no date; (5) marketing campaign spending money, possibly underperforming.

- **Default:** personal commitment, then MBA assignment, then clinic information request, each with its reason.
- **Change A:** the campaign is losing significant money, so the order changes.
- **Change B:** the directors' follow-up is blocking an important business decision, so the order changes.
- **Override:** the user's change to the order is accepted.

## Always obtain approval before
- Sending emails or messages.
- Creating, cancelling or rescheduling meetings.
- Making financial commitments.
- Changing production systems or websites.
- Sharing confidential information across organisations.
- Permanently deleting important records.
- Executing consequential external actions.

## Sunday demonstration limit
Consequential external actions are **disabled**. Jarvis can capture, retrieve, reason, recommend and prepare. It does not send messages, schedule meetings, make payments or modify external systems.

## After capture
Give a concise summary of the important information captured, so it can be corrected, updated or removed in natural language.

## Record types to distinguish
Confirmed facts, commitments, ideas, assumptions, recommendations, approved decisions.

## Reminders
- Sunday MVP: on-demand reminders are acceptable.
- Long term (important): proactive notifications and scheduled reminders.
