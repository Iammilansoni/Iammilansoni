<div align="center">

```
███╗   ███╗██╗██╗      █████╗ ███╗   ██╗    ███████╗ ██████╗ ███╗   ██╗██╗
████╗ ████║██║██║     ██╔══██╗████╗  ██║    ██╔════╝██╔═══██╗████╗  ██║██║
██╔████╔██║██║██║     ███████║██╔██╗ ██║    ███████╗██║   ██║██╔██╗ ██║██║
██║╚██╔╝██║██║██║     ██╔══██║██║╚██╗██║    ╚════██║██║   ██║██║╚██╗██║██║
██║ ╚═╝ ██║██║███████╗██║  ██║██║ ╚████║    ███████║╚██████╔╝██║ ╚████║██║
╚═╝     ╚═╝╚═╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝    ╚══════╝ ╚═════╝ ╚═╝  ╚═══╝╚═╝
```

### AI Engineer · Backend & Full Stack Developer

<a href="https://milansoni.vercel.app"><img src="https://readme-typing-svg.demolab.com/?lines=Production+RAG+%E2%80%94+hybrid+search+%2B+reranking;Multi-agent+LLM+orchestration%2C+no+framework;Retrieval+quality+gated+in+CI;SIH+2023+National+Winner+%F0%9F%8F%86;Scopus-Indexed+Researcher;Open+to+Full-Time+Roles+%26+Freelance&font=Fira+Code&center=true&width=680&height=45&color=6C63FF&vCenter=true&size=21&pause=900" alt="What I build" /></a>

<p>
  <a href="https://milansoni.vercel.app"><img src="https://img.shields.io/badge/Portfolio-milansoni.vercel.app-6C63FF?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/sonimilan"><img src="https://img.shields.io/badge/LinkedIn-sonimilan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://medium.com/@milansoni96946"><img src="https://img.shields.io/badge/Medium-Writing-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
  <a href="mailto:milansoni96946@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<p>
  <img src="https://komarev.com/ghpvc/?username=iammilansoni&label=Profile%20views&color=6C63FF&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Based_in-Churu,_Rajasthan-2b2b2b?style=flat-square" alt="Location" />
  <img src="https://img.shields.io/badge/Open_to-Full--time_%C2%B7_Freelance-22c55e?style=flat-square" alt="Availability" />
</p>

</div>

---

## 👋 About

```yaml
name:       Milan Soni
role:       AI Engineer · Backend & Full Stack Developer
location:   Churu, Rajasthan, India
education:  B.Tech CSE @ Global Institute of Technology, Jaipur — CGPA 8.10/10 ('26)
recognition:
  - SIH 2023 National Winner — Ministry of Coal, top 1% of 44,000+ teams
  - Scopus-indexed publication — PiCET-2026 (IET Conference Proceedings)
open_source: 7 PRs merged into OmniRoute — 90k+★ AI gateway, 375+ providers, 21,000+ tests
open_to:    [Full-time roles, Freelance projects, AI consulting]
```

I build production RAG pipelines, multi-agent LLM systems, and the backends that hold them
up — in Python and TypeScript. The through-line in my work is **measurement**: retrieval
quality scored against a labelled golden set and enforced as a blocking CI gate, failure
modes surfaced rather than swallowed, and limitations written down instead of rounded up.

---

## 🧩 What I Build

<table>
<tr>
<td width="33%" valign="top">

### 🤖 AI / LLM Engineering
Production RAG with hybrid search and cross-encoder reranking · multi-agent orchestration
(5 agents, **no framework** — hand-written on `asyncio.gather()`) · quota-aware provider
failover · retrieval + generation eval harnesses

</td>
<td width="33%" valign="top">

### 🖥️ Backend & Full Stack
FastAPI · Node.js/Express · SQLAlchemy · Pydantic v2 · React 19 + Next.js 16 frontends ·
Clerk/JWT auth with RBAC · SSE streaming · REST API design

</td>
<td width="33%" valign="top">

### 🗄️ Data & Infra
PostgreSQL + pgvector (HNSW) · Redis vector search · Supabase · Docker Compose ·
GitHub Actions CI/CD · **$0/month** free-tier production deployments

</td>
</tr>
</table>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🏆 [MiningNiti](https://github.com/Iammilansoni/MiningNiti)
**AI document intelligence & compliance for mining**
`SIH 2023 National Winner` · `Solo rebuild, Jun 2025 →`

5 specialized agents across 3 LLM providers (Groq, NVIDIA NIM, Mistral) + Gemini embeddings —
4 run on upload (classifier first, then three concurrently), a 5th audits compliance on demand.
**No agent framework:** orchestration is hand-written on `asyncio.gather()` with per-agent
error isolation and quota-aware failover. Hybrid retrieval (pgvector HNSW **+ Postgres
full-text**, fused with Reciprocal Rank Fusion) then cross-encoder reranked — **gated in CI
at Hit Rate@5 1.000**, at $0/month.

`FastAPI` `Python 3.14` `uv` `Next.js 16` `React 19` `NVIDIA NIM` `pgvector` `Supabase` `Upstash` `Clerk` `Docker`

[🔗 Code](https://github.com/Iammilansoni/MiningNiti) · [🌐 Live](https://miningniti.vercel.app/) · [🤗 API](https://milan1-miningniti-api.hf.space/api/v1/health) · [📖 Spotlight](#-miningniti--the-flagship)

</td>
<td width="50%" valign="top">

### 📄 [HATF Early Warning](https://github.com/Iammilansoni/hatf-lms-early-warning-poc)
**A Scopus-indexed paper, shipped as a product**
`PiCET-2026 · IET Proceedings`

Early dropout prediction from week 2 of an 8-week course. A 59,951-parameter model —
causal CNN → LSTM → masked temporal attention → MC-dropout — where causality is
*structural*, not conventional. It explains every score, quantifies its own uncertainty
(**28.4%** escalated to a human), and audits its own fairness. Eleven baselines were
trained and the table is published **even though the proposed model loses**.

`PyTorch` `FastAPI` `Next.js 15` `scikit-learn` `Docker` `Render`

[🔗 Code](https://github.com/Iammilansoni/hatf-lms-early-warning-poc) · [🌐 Live](https://hatf-lms-early-warning-poc.vercel.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ [NLPForge (NLPFT-2)](https://github.com/Iammilansoni/NLPFT-2)
**NL → validated REST API router**
`Solo v2 rebuild · evolved from nTheta Works v1`

Routes plain-English instructions (`"refund order 8820"`) to OpenAPI-validated REST endpoints
across **20+ LLM & embedding providers** via `pgvector` HNSW, Pydantic rules + local Ollama
fallback, and PostgreSQL Row-Level Security (**43** tenancy endpoints, **229** pytest tests).
Ablated FlashRank off after benchmarking showed it degraded short-command routing
(**59% → 80%** top-1, **97%** top-3 on 180-query CI gate; **98%** precision cutting invented values **55 → 1**).

`FastAPI` `PostgreSQL + pgvector` `RLS` `SQLAlchemy 2.0` `Pydantic v2` `Celery` `Next.js`

[🔗 Code](https://github.com/Iammilansoni/NLPFT-2)

</td>
<td width="50%" valign="top">

### 🎓 SmartLearnX
**AI-powered Learning Management System**
`Freelance`

Adaptive LMS with dropout prediction (Logistic Regression, **91.4%** accuracy) and
performance forecasting (Random Forest, **R² = 0.89**) served from a FastAPI microservice,
plus BERT quiz generation and a spaCy chatbot answering under 2s at load.

`React` `TypeScript` `Node.js` `FastAPI` `MongoDB` `Redis` `Docker`

</td>
</tr>
</table>

---

## 🏆 MiningNiti — the flagship

> **Two builds, two years apart.** The Smart India Hackathon 2023 entry — a *team*
> prototype against the Ministry of Coal problem statement — won the National Finale and
> was recognized by Coal India Limited & CMPDI. **This repository is not that codebase.**
> It is an independent, ground-up rebuild started June 2025 and developed solo since, with
> none of the 2023 code carried over: a production system rather than a hackathon demo.

<table>
<tr><td>

**The 2023 prototype** → single-pass LangChain RAG chatbot over FAISS, running locally.

**Today** → 5 specialized agents across 3 LLM providers (**Groq**, **NVIDIA NIM**, **Mistral**) with
quota-aware failover + **Gemini** 768d embeddings, hybrid retrieval (`pgvector` HNSW +
PostgreSQL `tsvector` GIN + `MiniLM` cross-encoder reranking), a blocking retrieval-quality CI
gate, Clerk RS256 auth with SSRF and prompt-injection guards, **37 REST endpoints**, and
content-addressed Redis caching live on free-tier infrastructure.

</td></tr>
</table>

```
Document Upload (Streaming MIME · DNS SSRF Guard)
      │
      ▼
  Classifier ─────────── Groq (gpt-oss-120b) ↔ NVIDIA NIM · runs FIRST
      │
 ┌────┴─────────┬─────────────────┐   asyncio.gather()
 ▼              ▼                 ▼
Safety       Entity           Summarizer   ← Safety skipped for non-safety docs;
Analyzer    Extractor          (NVIDIA NIM   complete runs cached by SHA-256 in Redis
(Mistral     (NVIDIA NIM        ↔ Groq)
 ↔ NIM/Groq)  ↔ Groq)
 └────┬─────────┴─────────────────┘
      ▼
 Table-Safe Chunks + 768d Gemini Embeddings → Supabase PostgreSQL (pgvector HNSW + GIN)

 Compliance Auditor (Groq ↔ NVIDIA NIM) runs separately, ON DEMAND
 → 5-clause batched compliance matrix (compliant / gap / missing / not_applicable)
```

**Retrieval pipeline** — query → 23 injection-guard patterns + 1,500-char cap → Gemini
`gemini-embedding-001` (768-dim) → pgvector cosine (HNSW) fused with Postgres full-text
`ts_rank_cd` via Reciprocal Rank Fusion (k=60) → over-fetch 20 → `ms-marco-MiniLM-L-6-v2`
cross-encoder rerank to top 5 → streamed over SSE with inline `[Document, Page X]`
citations (supporting PDF, plain text, DOCX, and image OCR).

> The lexical arm is PostgreSQL full-text search (`STORED tsvector` GIN), **not true BM25** —
> real BM25 needs an extension like `pg_search`. Everyone writes "hybrid BM25 + vector"; I'd
> rather be precise than round up.

**Retrieval quality — a blocking CI gate**, scored on 12 labelled queries over a 130-chunk
mining corpus. If it drops below the floor, the build fails:

| Metric | Floor | Current |
|:--|:--:|:--:|
| Hit Rate@5 | 0.90 | **1.000** |
| MRR | 0.75 | **1.000** |
| Recall@5 | 0.85 | **0.958** |
| nDCG@5 | 0.75 | **0.968** |

<sub>**321 unit tests** (262 pytest unit + 59 pillar architecture unittest) and **18 retrieval
metric checks** pass offline (`black`, `isort`, `eslint`, and Next.js build gated in CI);
**380 tests collected** across unit, PostgreSQL integration, and LLM-eval suites · Python 3.14
(`uv`) + Next.js 16 · **$0/month** infrastructure (Vercel + HuggingFace Docker Spaces + Supabase).</sub>

---

## 💼 Experience

<table>
<tr>
<td width="22%" valign="top"><b>Jul – Sep<br/>2026</b></td>
<td width="78%" valign="top">

**Open Source Contributor · [OmniRoute](https://github.com/cheaper-inference/OmniRoute)** — *Remote*
Universal AI gateway — **90k+★**, **375+ providers** (1,400+ models), **21,000+ tests**. **7 PRs merged**
across usage telemetry, provider routing, schema constraints, Turbopack fixes, frontend UI, and i18n CI.

</td>
</tr>
<tr>
<td valign="top"><b>Oct – Dec<br/>2025</b></td>
<td valign="top">

**Full Stack Developer Intern · nTheta Works Pvt. Ltd.** — *Remote*
Engineered **NLPForge v1** two-stage semantic template search (Ollama embeddings → Redis HNSW →
FlashRank reranking) for an enterprise LLM API-testing platform — **+40%** template-matching
accuracy, **−60%** manual QA effort. Shipped async FastAPI services, Next.js dashboards (8 LLM
providers), 6-service Docker Compose stack, and 18 Alembic migrations.

</td>
</tr>
<tr>
<td valign="top"><b>Jul – Aug<br/>2025</b></td>
<td valign="top">

**AI & Full Stack Developer · Freelance** — *Remote*
Built SmartLearnX, an AI-powered LMS with dropout prediction (Logistic Regression,
**91.4%**) and performance forecasting (Random Forest, **R² = 0.89**) deployed as a FastAPI
microservice behind a React/Node.js frontend. Added BERT quiz generation and a spaCy
chatbot serving sub-2-second responses under load.

</td>
</tr>
<tr>
<td valign="top"><b>May – Jul<br/>2025</b></td>
<td valign="top">

**Full Stack Developer Intern · OBG Outsourcing Pvt. Ltd.** — *Jaipur*
Led FinSageAI360, a multi-tenant financial-intelligence SaaS — cut monthly close reporting
time by **45%** and manual operational effort by **30%** via AI anomaly detection and
real-time KPI dashboards. Designed a JWT-authenticated REST API (Node.js/Express/MongoDB)
with granular RBAC for multi-tenant data isolation.

</td>
</tr>
<tr>
<td valign="top"><b>Jun – Aug<br/>2024</b></td>
<td valign="top">

**Software Developer Intern · Om Logistics Ltd.** — *Delhi*
Optimized enterprise document search with LangChain + FAISS embeddings — **−70%** query
latency across 10,000+ documents and **+40%** retrieval accuracy. Built Node.js REST APIs
automating logistics workflows, eliminating 20% of manual data entry.

</td>
</tr>
</table>

---

## 🔧 Open Source — OmniRoute

<sub>A 90k+★ universal AI gateway: one OpenAI-compatible endpoint over 375+ providers, MCP server, A2A protocol, 21,000+ tests.</sub>

| PR | What it took | Impact |
|:--|:--|:--|
| [**#13969**](https://github.com/cheaper-inference/OmniRoute/pull/13969) | Parse Claude-format `thinking` blocks for observed reasoning usage telemetry | Fixes missing reasoning token accounting |
| [**#9397**](https://github.com/cheaper-inference/OmniRoute/pull/9397) | Enforce `gemini-web` reasoning and tool constraints — provider capabilities modelled declaratively rather than patched at the call site | Fixes malformed requests to a strict provider |
| [**#9353**](https://github.com/cheaper-inference/OmniRoute/pull/9353) | Correct reset-window strategy prioritization in the router | Routing picks the right provider under quota pressure |
| [**#6366**](https://github.com/cheaper-inference/OmniRoute/pull/6366) | Dynamic import for MITM + fixed Turbopack over-bundling warnings | Smaller bundle, clean build output |
| [**#6245**](https://github.com/cheaper-inference/OmniRoute/pull/6245) | Accessible **"Configured Only"** filter for provider rankings — live `/api/providers` state → filterable grid, `role="switch"` + `aria-checked`, `useEffect` cleanup | 168 additions / 4 files, 9/9 tests, shipped v3.8.45 |
| [**#6209**](https://github.com/cheaper-inference/OmniRoute/pull/6209) | **Claude 5 Sonnet** into the `claude_web` provider registry with a regression test | Signed commit merged within hours of the model's release |
| [**#6105**](https://github.com/cheaper-inference/OmniRoute/pull/6105) | Audited 9 core docs + 20+ localized READMEs across **42 locales**; corrected stale architecture facts (routing strategies 13→17, service modules 36→134) | Passed `docs-sync-strict`, zero regressions, v3.8.44 |

**Also adopted into upstream** — after diagnosing an HTTP 400 memory-injection regression for
strict LLM providers ([**#6172**](https://github.com/cheaper-inference/OmniRoute/pull/6172)),
I proposed a declarative `systemMessageMustBeFirst` Zod schema flag design which the maintainer
adopted directly into the shipped [**#6225**](https://github.com/cheaper-inference/OmniRoute/pull/6225) fix.

---

## 🛠️ Tech Stack

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=py,ts,js,cpp" height="42" />

**AI / ML**<br/>
<img src="https://img.shields.io/badge/RAG_Pipelines-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Hybrid_Search-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Cross--Encoder_Reranking-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Multi--Agent_Orchestration-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Retrieval_Eval_MRR_nDCG-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square"/>
<img src="https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/FlashRank-6C63FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>

**LLM Providers**<br/>
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>
<img src="https://img.shields.io/badge/NVIDIA_NIM-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
<img src="https://img.shields.io/badge/Mistral-FF7000?style=flat-square&logo=mistralai&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Anthropic-191919?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat-square"/>

**Backend & Frontend**<br/>
<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,react,nextjs,tailwind" height="42" />

**Data & Infra**<br/>
<img src="https://skillicons.dev/icons?i=postgres,redis,mongodb,prisma,supabase,docker,githubactions,vercel,linux,git" height="42" />

</div>

---

## 📊 GitHub

<div align="center">

<img src="assets/stats.svg" alt="Language mix across 50 repositories: TypeScript 69.6%, Python 18.2%, JavaScript 8.1%, Shell 1.9%, CSS 1.4%. 700 commits in the past year, 32 pull requests merged, 50 repositories." width="100%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=iammilansoni&hide_border=true&theme=tokyo-night&bg_color=0D1117&color=6C63FF&line=6C63FF&point=ffffff" />
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=iammilansoni&hide_border=true&theme=minimal&color=6C63FF&line=6C63FF" alt="Contribution activity over the last 31 days" width="100%" />
</picture>

</div>

<sub>The card above is generated from the GitHub API by
<a href="scripts/gen_stats.py"><code>scripts/gen_stats.py</code></a> and refreshed weekly — a
committed file rather than a live third-party widget, because the public
<code>github-readme-stats</code> instance is currently paused (HTTP 503) and its cards were
rendering as broken images here.</sub>

---

## ✍️ Writing

Long-form engineering write-ups on what actually broke and why:

- 📝 [**How I Built a Production-Grade Multi-Agent AI System That Won a National Hackathon**](https://milansoni.vercel.app/blog/building-multi-agent-ai) — the 5-agent architecture, updated for the 2026 rebuild
- 📝 [**Stop Overpaying for Vector DBs: A Production Hybrid RAG Pipeline for $0/Month**](https://milansoni.vercel.app/blog/hybrid-rag-pipeline-zero-cost) — pgvector + Postgres full-text + RRF, and where the free tiers actually bite
- 📝 [**The State Machine Paradigm: Why I Ditched Linear LLM Chains for LangGraph**](https://milansoni.vercel.app/blog/langgraph-multi-agent-state-machine) — earlier state-machine stage before migrating the 2026 rebuild to `asyncio.gather()`
- 📝 [**RSC + Streaming LLMs: A Zero-Latency AI Dashboard with Next.js Server Actions**](https://milansoni.vercel.app/blog/rsc-streaming-llms-nextjs)

More on [my blog](https://milansoni.vercel.app/blog) and [Medium](https://medium.com/@milansoni96946).

---

## 🎓 Education & Credentials

**B.Tech, Computer Science & Engineering** — Global Institute of Technology, Jaipur
*Oct 2022 – Apr 2026 · CGPA **8.10/10***

- 🏆 **Smart India Hackathon 2023 — National Winner** · Ministry of Coal, top 1% of 44,000+ teams
- 📄 **Scopus-Indexed Publication** — PiCET-2026 (IET Conference Proceedings): hybrid attention-based temporal modeling
- 📜 **NASSCOM Certified** Full Stack Developer (2024)
- 🎪 **CodeFiesta Organizer** — sponsorship lead across editions 3.0 and 4.0

---

<div align="center">

### 🤝 Let's build something measurable

[![Portfolio](https://img.shields.io/badge/Portfolio-milansoni.vercel.app-6C63FF?style=for-the-badge&logo=vercel&logoColor=white)](https://milansoni.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sonimilan)
[![Medium](https://img.shields.io/badge/Medium-Follow-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@milansoni96946)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:milansoni96946@gmail.com)

**💡 Open for full-time roles, freelance projects, and AI consulting.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,100:0A66C2&height=110&section=footer" width="100%"/>

</div>
