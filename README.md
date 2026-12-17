<h1 align="center">Redowan Ahmed Farhan</h1>

<p align="center">
  <b>AI Automation Strategist &amp; Engineer</b> — decision layer · AI agents · RAG · LLM pipelines<br/>
  I decide what's worth automating, build it in whatever stack fits — n8n, Python, TypeScript — and prove the result.<br/>
  I also build the tooling that keeps those systems honest: linting, evals, reliability patterns.
</p>

<p align="center">
  <b>Open to freelance &amp; full-time roles</b><br/><br/>
  <a href="https://redowanfarhan.com/"><img src="https://img.shields.io/badge/Website-E8915A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="mailto:redowanfarhan@gmail.com"><img src="https://img.shields.io/badge/Gmail-C5493A?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/></a>
  <a href="https://linkedin.com/in/redowan-ahmed-farhan"><img src="https://img.shields.io/badge/LinkedIn-2F6DB5?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8%2BPC9zdmc%2B" alt="LinkedIn"/></a>
  <a href="https://n8n.io/creators/redowanfarhan/"><img src="https://img.shields.io/badge/n8n_Creator-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n creator profile"/></a>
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

### 🛠️ Open-source work

**[n8n Workflow Portfolio →](https://github.com/Redsf/n8n-workflows)** — **115 automation workflows**, each in its own folder with a full README: trigger, node-by-node flow, setup, and error handling. 🏅 **Official n8n creator** — selected workflows are on n8n's marketplace: **[n8n.io/creators/redowanfarhan →](https://n8n.io/creators/redowanfarhan/)**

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

<h3 align="center">🧰 Tech I work with</h3>

<p align="center">
  <img alt="n8n, Python, TypeScript, JavaScript, MCP, LangChain, Claude Code, OpenAI, Gemini, Groq, Mistral, Supabase, PostgreSQL, PGVector, Pinecone, Qdrant, Gmail, Slack, Shopify, Google Workspace, Notion, Airtable" src="assets/tools.svg">
</p>

<p align="center">
  📍 Dhaka, Bangladesh · working with clients in the UK, US and EU<br/>
  <a href="https://linkedin.com/in/redowan-ahmed-farhan">LinkedIn</a> ·
  <a href="mailto:redowanfarhan@gmail.com">redowanfarhan@gmail.com</a> ·
  <a href="https://n8n.io/creators/redowanfarhan/">n8n creator profile</a>
</p>
