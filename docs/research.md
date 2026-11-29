# Personal Jarvis — Research (Exercise A3)

**Date:** 27 November 2026 · **Status:** Revised draft for review

**Labels:** `[V]` checked in an opened source · `[S]` secondary source or search excerpt only · `[A]` assumption · `[H]` hypothesis · `[U]` could not verify

## Summary
- **Closest competitor:** Saner.AI. It already does conversational capture, memory and daily planning. `[V]` [1]
- **What it appears to miss:** a strict never-invent rule, data classification and boundaries between organisations. Not seen on the pages checked; needs a product trial. `[U]`
- **Differentiation:** weak as a feature list; possible as a combination and a personal fit. Unproven. `[H]`
- **Biggest data risk:** free-tier Gemini content is used to improve Google's products. `[V]` [8]
- **Biggest gap:** no evidence yet of what the problem costs, and no user interviews. `[U]`

## 1. Problem: who has it, how often, what it costs
**Who**
- The founder: operational overload, fragmented knowledge, forgotten commitments and weak follow-through across IT, business, websites, marketing, study and personal life. Self-report. `[A]`
- Others who juggle several roles are likely to share it. `[H]`

**How often**
- Microsoft 365 users were interrupted about every 2 minutes in core hours. This figure is for the **top 20% by message volume**, and the telemetry excludes EU and education tenants. `[V]` [2]
- In a survey of 31,000 knowledge workers in 31 markets, 48% of employees and 52% of leaders said work felt chaotic and fragmented. `[V]` [2]
- Among 36 information workers observed for 889 hours, 889 of 5,089 task switches (18%) were self-interruptions. Resuming took longer than after external interruptions or completing an event. 2011 study. `[V]` [3]
- How often commitments are actually forgotten, by the founder or others. `[U]`

**What it costs**
- No source checked gives a money or time cost for forgotten commitments among multi-role people. `[U]`
- These studies are about interruptions and employees, not this exact problem or Kenyan multi-role operators. `[V]`
- Proposed baseline: for two weeks, log missed or late commitments, their consequence and time spent reconstructing context. `[A]`

## 2. Users: who would use it first, and why
- First: the founder, who has the problem, can test daily and can correct mistakes. `[A]`
- Next: solo operators and consultants serving several organisations, who need context kept apart. `[H]`
- Later: other entrepreneurs and business operators. `[H]`
- Demand, willingness to pay and preferred channel: no interviews or survey yet. `[U]`

## 3. Competitors: what they do, what they miss
"Misses" means **not described on the pages checked**, not proven absent. No product was trialled.

| Product | What it does | What it appears to miss | List price (USD) | Label |
|---|---|---|---|---|
| **Saner.AI** (closest) | Talk or type capture, one workspace for notes, tasks and calendar, says what to do first, daily plan and brief, asks before moving overdue tasks [1] | Never-invent rule, data classes, boundaries between organisations, a dedicated explanation feature, clear export | Free; $12 or $20 monthly; $8 or $16 billed yearly [4] | `[V]` does, `[U]` misses |
| Lindy | Remembers clients and preferences, weekday brief, sign-off for outside actions at first [5] | No prioritisation feature or export described | Team from $29.99 per user monthly; limited free trial [6] | `[V]` / `[U]` |
| Motion | AI tasks, projects, calendar, meetings, docs [7] | Memory not mentioned on the pricing page | $19 and $29 per seat; page also showed "not available" [7] | `[V]` / `[U]` |
| Reclaim.ai | Schedules focus time, habits and meetings [9] | Knowledge and decision memory not described (pricing page only, partly read) | Free; $10 to $22 per seat [9] | `[V]` / `[U]` |
| Notion | Workspace docs and databases with agents and meeting notes [10] | Personal prioritisation not described (pricing page only) | Business $20 per seat for agents [10] | `[V]` / `[U]` |

**Why Saner.AI is closest:** it targets the same overload with conversation, memory and a daily plan. It also says it does not train on user data and encrypts it. `[V]` [1]

**A contrast to test:** Saner.AI's own blog says brain dumps become to-dos "with suggested deadlines". Jarvis must never invent one. Suggested may not mean saved without consent. `[V]` it says so; behaviour untested [11]

**Open-source substitute:** OpenClaw is free software (model use is paid), runs on your own machine, keeps memory as local Markdown and supports scheduled jobs. Its source also warns of security concerns. `[V]` [12]

### Is the differentiation meaningful?
- Not unique on their own: memory, daily planning, approvals, local Markdown files. `[V]` [1] [5] [12]
- Candidate edge: never inventing details, explained and overridable priorities, data classification, and separation between organisations, together in a file-based memory the user owns. `[H]`
- Verdict: worthwhile as a personal tool and learning project; **commercial differentiation is not established**. `[H]`
- Test: run the same synthetic week and prioritisation scenario in Saner.AI and Jarvis, and compare invented details, ranking, reasons and corrections. `[A]`

## 4. Risks
Ratings are judgement. This is not legal advice.

### 4.1 Data
- **High.** Unpaid Gemini API content is used to improve Google's products; reviewers may read it. Paid content is not used that way. `[V]` [8] [13]
- **High.** The Curator keeps the wiki locally, but ingest, chat and AI clean-up call Gemini, Anthropic or OpenRouter. Local models are not yet available. `[V]` [14]
- **High.** What OpenCode's model receives through MCP, and each provider's retention, are not mapped. `[U]`
- Mitigation, confirmed for this weekend: synthetic data, course material and public information only in The Curator.

### 4.2 Kenya: Data Protection Act, 2019
Text checked is the 2019 Act; later amendments were not checked. `[V]` [15]
- Applies to controllers and processors in Kenya, and to some abroad processing data of people in Kenya (s.4).
- Purely personal or household activity is exempt (s.51(2)(a)). Work, client and business data are unlikely to qualify. `[A]`
- Principles and privacy by design (s.25, s.41).
- Impact assessment where high risk is likely, filed 60 days before processing (s.31).
- Breach notice to the Commissioner within 72 hours (s.43).
- Extra conditions for health data (s.46).
- Transfers abroad need safeguards or another listed ground (s.48); sensitive data needs consent and safeguards (s.49).
- Registration (s.18): exempt only if turnover is under KES 5 million **and** staff under 10; some sectors, including education and health care, must register regardless. The guidance is inconsistent on the exact staff threshold. `[V]` [16]
- Cloud processing on servers outside Kenya counts as a cross-border transfer; the Commissioner's guidance calls for an impact assessment for each such deployment, processing agreements and documented transfers. The note is undated and does not mention AI. `[V]` [23]
- Whether the founder or Jarvis is controller or processor for each organisation, and whether registration is needed. `[U]`

### 4.3 EU: GDPR
- Reaches organisations outside the EU mainly if established there or targeting or monitoring people in the EU (Art. 3). `[S]` [17]
- The household exemption does not cover activity with a professional or commercial link; mixed private and business contacts are not exempt. `[S]` [18]
- A synthetic-data demo holds little or no real personal data; offering Jarvis to people in the EU would change this. `[A]`

### 4.4 EU: AI Act
- Applies to providers placing AI systems on the EU market wherever they are based, and where output is used in the EU (Art. 2(1)). `[V]` [19]
- Individuals' purely personal, non-professional use is exempt from **deployer** duties only (Art. 2(10)). `[V]` [19]
- Since 2 August 2026, providers of systems that talk to people must tell them it is AI, unless obvious (Art. 50). `[V]` [20]
- Whether the course demo counts as placing on the EU market. `[U]`

### 4.5 Product and delivery
- **High.** Invented deadlines or commitments. Test explicitly. `[A]`
- **Medium.** Instructions hidden in captured text. Treat as information; no external actions. `[A]`
- **Medium.** Weekend delivery. Build the smallest end-to-end flow first. `[A]`

## 5. Cost: building, operating, scaling
**Building**
- Claude Pro, required by the course: about €20 a month. Syllabus. `[V]`
- The Curator, OpenCode, GitHub and Cloudflare have free options according to the course. Limits not checked. `[S]`
- Founder's time: hours not confirmed. `[U]`

**Operating, model fees only**
Assumed per user per month: 600 interactions, each 8,000 input and 800 output tokens. Agent steps can multiply this. `[A]`

| Model | Price per million tokens, in / out | 1 user | 100 users |
|---|---|---|---|
| Claude Haiku 5.5 [21] | $0.10 / $0.50 | $0.72 | $72 |
| Gemini 3.8 Flash, to 31 Dec 2026 [13] | $0.75 / $3.75 | $5.40 | $540 |
| Gemini 3.8 Flash, from 1 Jan 2027 [13] | $1.50 / $7.50 | $10.80 | $1,080 |
| Claude Sonnet 5.5 [21] | $2 / $10 | $14.40 | $1,440 |

- Prices are list prices `[V]`; the totals are estimates `[A]`. Cheapest does not mean good enough.
- The Curator's author puts moderate solo use at about €5 a month. `[V]` [22]
- Which model Atlas will use. `[U]`

**Scaling**
- Beyond model fees: hosting, storage, authentication, per-user isolation, backups, monitoring, support and legal work. `[U]`
- The weekend design is single-user; multi-user cost cannot be inferred from it. `[A]`

## 6. Research gaps
1. Trial Saner.AI (free plan) with synthetic data.
2. Interview three to five possible users.
3. Run the two-week baseline log.
4. Map every data flow and retention period, including OpenCode and MCP.
5. Qualified advice on Kenyan roles, registration and impact assessment.
6. Measure real token use after the first build.
7. Review product documentation and privacy policies, not only marketing and pricing pages.
8. Check hosting free-tier limits.
9. Compare general assistants with memory, such as ChatGPT and Claude. Not researched; they may be the substitute most people already have. `[U]`
10. Research Atlas (Conduit) and OpenCode.

## 7. Audit of the first draft
- Added: frequency evidence, "what they miss", closest competitor, OpenClaw, Kenyan Act sections, operating and scaling costs, labels.
- Corrected: the Curator €5 estimate is not tied to an earlier beta; "these products cover capture, scheduling and notes" was too broad; the GDPR line had no source.
- Replaced: the secondary summary of Kenyan transfer rules with the Act and the Commissioner's guidance.
- Updated: Lindy's Team price now reads $29.99, not $49.99.
- Checked: the repeated 889 (hours and self-interruptions) is what the paper reports.
- Method: lecturer's exact prompt, web search, 27 November 2026.

## Sources
1. [Saner.AI home](https://www.saner.ai/)
2. [Microsoft WorkLab: the infinite workday](https://microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday)
3. [Dabbish, Mark and González, CHI 2011](https://www.ics.uci.edu/~gmark/Home_page/Publications_files/CHI%202011%20Self-interruption.pdf)
4. [Saner.AI pricing](https://www.saner.ai/pricing)
5. [Lindy home](https://www.lindy.ai/)
6. [Lindy pricing](https://www.lindy.ai/pricing)
7. [Motion pricing](https://www.usemotion.com/pricing)
8. [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
9. [Reclaim.ai pricing](https://reclaim.ai/pricing)
10. [Notion pricing](https://www.notion.com/pricing)
11. [Saner.AI blog](https://www.saner.ai/blogs/best-conversational-ai-assistants)
12. [DigitalOcean: What is OpenClaw](https://www.digitalocean.com/resources/articles/what-is-openclaw)
13. [Gemini API pricing](https://aistudio.google.com/docs/pricing)
14. [The Curator repository](https://github.com/talirezun/the-curator)
15. [Kenya Data Protection Act, 2019](https://www.odpc.go.ke/wp-content/uploads/2024/02/TheDataProtectionAct__No24of2019.pdf)
16. [ODPC registration guidance](https://www.odpc.go.ke/wp-content/uploads/2024/02/ODPC-Guidance-Note-on-Registration-of-Data-Controllers-and-Data-Processors.pdf)
17. [Helbing: GDPR scope](https://www.thomashelbing.com/en/wissen/dsgvo-hub/einzelthemen/anwendungsbereich-der-dsgvo)
18. [Helbing: GDPR material scope](https://www.thomashelbing.com/en/wissen/dsgvo-hub/einzelthemen/anwendungsbereich-der-dsgvo/1.3.1.1-sachlicher-anwendungsbereich)
19. [EU AI Act Service Desk: Article 2](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2)
20. [Morgan Lewis: Article 50](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2026/08/eu-ai-acts-transparency-rules-what-went-into-effect-on-2-august)
21. [Claude pricing documentation](https://platform.claude.com/docs/en/about-claude/pricing)
22. [The Curator product update](https://talirezun.substack.com/p/the-curator-product-update)
23. [ODPC guidance note on cross-border transfers](https://www.odpc.go.ke/wp-content/uploads/2026/04/Guidance-Note-on-Cross-border-Data-Transfers.pdf)

Sources were opened on 27 November 2026 or earlier in this exercise. Long pages were read through a summarising fetch tool, and the Reclaim.ai page only in part.

Also used: the course syllabus (EMBA 23 ZG) and MVP-DIRECTION.md.
