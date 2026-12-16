<h1 align="center">Redowan Ahmed Farhan</h1>

<p align="center">
  <b>AI Automation Strategist &amp; Engineer</b> — decision layer · AI agents · RAG · LLM pipelines<br/>
  I decide what's worth automating, build it in whatever stack fits — n8n, Python, TypeScript — and prove the result.<br/>
  I also build the tooling that keeps those systems honest: linting, evals, reliability patterns.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white" alt="Pinecone"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

<p align="center">
  <b>Open to freelance &amp; full-time roles</b><br/>
  <a href="https://linkedin.com/in/redowan-ahmed-farhan">LinkedIn</a> ·
  <a href="mailto:redowanfarhan@gmail.com">Email</a> ·
  <a href="https://redowanahmed.netlify.app/">Website</a> ·
  <a href="https://n8n.io/creators/redowanfarhan/">n8n creator profile</a>
</p>

<p align="center">
  ⭐ <b><a href="https://github.com/Redsf/n8n-workflows">Get 115 ready-to-import n8n workflows</a></b><br/>
  🔎 <a href="https://redsf.github.io/n8n-workflows/">Search them all and copy any workflow in one click</a><br/>
  Free to use. <a href="https://github.com/Redsf">Follow me</a> to see new ones.
</p>

---

### 🚀 Start here

| You want to | Open this |
|---|---|
| Copy a working automation | [n8n-workflows](https://github.com/Redsf/n8n-workflows) |
| Check a workflow for leaked keys and missing error handling | [n8n-workflow-linter](https://github.com/Redsf/n8n-workflow-linter) |
| Test an AI agent before your customers do | [agent-evals](https://github.com/Redsf/agent-evals) |
| Ask an AI assistant why your n8n is failing | [mcp-n8n-ops](https://github.com/Redsf/mcp-n8n-ops) |
| Host n8n on your own server | [n8n-selfhost-stack](https://github.com/Redsf/n8n-selfhost-stack) |

---

### 📈 Selected results

> Systems I designed, built, and shipped to production. Real tools doing real work — not course demos.

| System | Stack | Outcome |
|---|---|---|
| **AI Inbound Voice Agent** · [repo](https://github.com/Redsf/ai-voice-agent-elevenlabs) | n8n · Webhooks · Custom KB | **75%** of calls handled with no human · **−70%** ops cost · 24/7 — [case study →](case-studies/ai-voice-agent-homeware.md) |
| **Cold Email Automation Engine** · [repo](https://github.com/Redsf/cold-email-outreach-engine) | n8n · Make · CRM | **−87%** manual outreach · 28% open / 8% reply · **10–12 meetings/mo** — [case study →](case-studies/cold-email-engine-saas.md) |
| **AI Lead Qualification & CRM Sync** | n8n · Apollo · LinkedIn · Slack | **10×** capacity · **500 leads/mo** · **−70%** research time |
| **Order & Fulfillment Sync** | n8n · Shopify · Courier API · WhatsApp | **1,500+ orders/mo** on autopilot · **−95%** entry errors · 3 hrs/day saved |
| **Abandoned Cart Recovery Engine** | n8n · Shopify · Email · WhatsApp | **14%** carts recovered · **+9%** monthly revenue · 0 manual follow-up |
| **AI Applicant Screening Pipeline** | n8n · LLM · Sheets | **200+ CVs/opening** · **−80%** screening time · shortlist in 24 hrs |
| **Internal Knowledge Chatbot** · [repo](https://github.com/Redsf/rag-internal-knowledge-chatbot) | n8n · Pinecone · Notion · Slack | Onboarding time **−50%** · answers cited to source — [case study →](case-studies/internal-knowledge-chatbot-fintech.md) |
| **Automated Invoice Processing** · [repo](https://github.com/Redsf/invoice-extraction-ai) | n8n · Gmail · LLM · Postgres · Xero | Month-end close from **3 days → near zero** — [case study →](case-studies/invoice-automation-logistics.md) |

<details>
<summary><b>How these are measured</b></summary>
<br/>

Every number above is a before-and-after on the same metric, not an estimate.
Baseline is captured from the client's own records before anything is built —
ticket volumes, time logs, close calendars, CRM exports. The after figure comes
from the same source over a comparable window once the system has been live long
enough to be representative. Percentages are against that baseline, never against
an industry benchmark. Where a number is reported by the client rather than
instrumented by me, the case study says so.

</details>

---

### 🛠️ Open-source work

**[n8n Workflow Portfolio →](https://github.com/Redsf/n8n-workflows)** — **115 automation workflows**, each in its own folder with a full README: trigger, node-by-node flow, setup, and error handling. Many are the credential-free reference builds of the production systems above. 🏅 **Official n8n creator** — selected workflows are on n8n's marketplace: **[n8n.io/creators/redowanfarhan →](https://n8n.io/creators/redowanfarhan/)**

Building automations is one job. Making them trustworthy is another. These are the tools I built for the second job — all tested, CI-green, and zero-dependency:

| Repo | What it does |
|---|---|
| **[n8n-workflow-linter](https://github.com/Redsf/n8n-workflow-linter)** | Static analysis for n8n JSON — catches leaked credentials, hardcoded secrets, missing error handling. CLI + GitHub Action + pre-commit hook. |
| **[agent-evals](https://github.com/Redsf/agent-evals)** | Evaluate any AI automation behind an HTTP endpoint. Deterministic-first graders plus adversarial checks: prompt injection, honest refusal, escalation. |
| **[mcp-n8n-ops](https://github.com/Redsf/mcp-n8n-ops)** | MCP server for operating n8n — ask an assistant what's failing, at which node, and since when. Read-only by default. |
| **[same-system-three-ways](https://github.com/Redsf/same-system-three-ways)** | One invoice extractor built in n8n, Python and TypeScript, then measured. LLM cost was identical to the cent and framework overhead under 1% of latency — so the real choice is operational, not technical. |
| **[ai-automation-reliability-patterns](https://github.com/Redsf/ai-automation-reliability-patterns)** | Six patterns that decide whether an automation survives production — idempotency, retry classification, circuit breaking, dead-lettering, human-gates, budget caps. Working code, not principles. |
| **[automation-roi-toolkit](https://github.com/Redsf/automation-roi-toolkit)** | Decide what's worth automating and prove the return. Counts the costs proposals omit: maintenance, exception handling, review time. Includes a worked example whose correct answer is "don't build it". |
| **[n8n-selfhost-stack](https://github.com/Redsf/n8n-selfhost-stack)** | Production-shaped self-hosted n8n: queue mode, Postgres, Redis, TLS, backups, metrics. |

---

### 🧪 How I know a system works

Anyone can ship a workflow that answers correctly in a demo. Production is where
it answers confidently and wrongly at 2am. Every flagship build carries an
**automated eval suite** you can re-run before and after any prompt, model, or
retrieval change:

| Repo | Cases | What gets scored |
|---|---|---|
| [rag-internal-knowledge-chatbot](https://github.com/Redsf/rag-internal-knowledge-chatbot/tree/main/evals) | 23 | Correctness, groundedness, citation rate, prompt-injection resistance |
| [ai-voice-agent-elevenlabs](https://github.com/Redsf/ai-voice-agent-elevenlabs/tree/main/evals) | 20 | Correctness, groundedness, **answer brevity** (TTS minutes are the bill), **escalation on safety-critical calls** |
| [invoice-extraction-ai](https://github.com/Redsf/invoice-extraction-ai/tree/main/evals) | 12 | Field accuracy, hallucinated fields, omissions, line-item counts, arithmetic self-consistency — fully deterministic, no LLM judge |
| [cold-email-outreach-engine](https://github.com/Redsf/cold-email-outreach-engine/tree/main/evals) | 12 | Deliverability, personalization, compliance, **fabricated claims about the lead** |

- **Adversarial cases are scored, not skipped:** prompt injection inside a supplier's invoice PDF, a caller asking the voice agent to guarantee a dish is nut-free for a severe allergy, an injection planted in a scraped lead field. The correct behaviour is to refuse or escalate.
- **CI on every push:** workflow JSON validation, a secret scan, a check for leaked credential IDs, and a report on missing error handling.
- **A cost model per build:** per-unit cost, the volume where the economics break, and the conditions under which I'd tell you not to build it.

---

### 🧭 How I work

1. **Map** the process and find the highest-cost manual step.
2. **Decide** what to automate — and just as important, what to escalate to a human.
3. **Build** with reliability first: retries, grounding, human-in-the-loop, error alerts.
4. **Measure** the outcome in hours saved, errors removed, or revenue recovered.

What that usually means in practice: **AI agents** (voice and chat, escalating to a human when unsure) · **RAG systems** (grounded in company docs, re-indexed nightly, answers with sources) · **business process automation** (cart recovery, lead routing and CRM sync, order pipelines, invoice extraction, applicant screening).

The strategy is where the value is. The build is how I prove it.

---

### 💬 What clients say

> ⭐⭐⭐⭐⭐ **75% inquiries automated**
> "We were drowning in unanswered enquiries after our Q4 push. Redowan's AI voice agent now handles three quarters of inbound calls end to end, and the handover notes it leaves for my team are honestly better than what we wrote ourselves."
> — *Oliver Bennett, Ecommerce Director — Homeware Brand, London, UK 🇬🇧*

> ⭐⭐⭐⭐⭐ **28% open rate · 87% time saved**
> "I've hired three agencies that promised outbound magic and delivered spam. Redowan's cold email engine books us 10 to 12 qualified meetings a month with reply detection and CRM sync baked in. My SDR got a full workday back every week."
> — *Rachel Donovan, VP Sales — B2B SaaS Platform, Austin, US 🇺🇸*

> ⭐⭐⭐⭐⭐ **Onboarding time cut 50%**
> "Our internal chatbot answers policy and product questions with source links attached and re-indexes our docs nightly. New-hire onboarding time dropped by half. Delivered in three weeks, exactly as scoped, not a day late."
> — *Élodie Rousseau, People & Ops Lead — Fintech Company, Lyon, FR 🇫🇷*

> ⭐⭐⭐⭐⭐ **3 days/month of manual work gone**
> "The invoice pipeline he built, Gmail to extraction to Xero, took our month-end close from three days of manual entry to basically zero. Anything that doesn't match the vendor list gets flagged for my team, so nothing dodgy slips through."
> — *Daniel Whitmore, Operations Director — Logistics Firm, Manchester, UK 🇬🇧*

---

### 🧰 Tech I work with

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg">
  <img alt="Automation: n8n, MCP, LangChain; AI models: Claude Code, OpenAI, Gemini, Groq, Mistral; Data: Supabase, PostgreSQL, PGVector, Pinecone, Qdrant; Apps: Gmail, Slack, Shopify, Workspace, Notion, Airtable; Code: Python, TypeScript, JavaScript" src="assets/tools-light.svg">
</picture>

<p align="center">
  📍 Dhaka, Bangladesh · working with clients in the UK, US and EU<br/>
  <a href="https://linkedin.com/in/redowan-ahmed-farhan">LinkedIn</a> ·
  <a href="mailto:redowanfarhan@gmail.com">redowanfarhan@gmail.com</a> ·
  <a href="https://n8n.io/creators/redowanfarhan/">n8n creator profile</a>
</p>
