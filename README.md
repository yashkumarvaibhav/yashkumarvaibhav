<h1 align="center">Yash Kumar Vaibhav</h1>

<p align="center">
  Software Engineer · Backend & Distributed Systems · Machine Learning & LLM Agents
</p>

<p align="center">
  <a href="https://yashkumarvaibhav.me"><img src="https://img.shields.io/badge/Portfolio-yashkumarvaibhav.me-277A75?style=flat-square" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/yashkumarvaibhav/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://codeforces.com/profile/yashkumarvaibhav"><img src="https://img.shields.io/badge/Codeforces-Expert_1860-1F8ACB?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces Expert, rating 1860"/></a>
  <a href="mailto:yashkumarvaibhav.official@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

I build backend and distributed systems in Python, C++, Go and Java, and apply machine learning and
LLM agents where their output can be checked. I finished my M.Tech coursework and exams in Computer
Science and Engineering at IIIT-Delhi in December 2026 (CGPA 9.52, batch topper), after a B.E. in CSE
from Thapar Institute.

Before the M.Tech, I built C++ components of a proprietary algorithmic-trading platform at SivaTech
Solutions, first as an intern and then on contract: market data, market state, strategies and order
execution.

**Code with Cisco 2026** finalist (top 75 of ~30,000) and Gold Flag Challenge winner ·
**Amazon ML Challenge 2026** Top 50 of 32,000+ teams · **HackerRank Orchestrate 2026** rank 54 of 4,094 ·
**Codeforces Expert** (1860, top 3.3%)

## Featured work

### naukri247 — tech job search engine for India · [naukri247.tech](https://naukri247.tech)

Go · Java (Spring Boot) · PostgreSQL · Azure · Cloudflare Workers · TypeScript

Collects openings straight from employer career sites: a Go crawler reads 13 hiring systems, including
Workday, Greenhouse, Lever and Ashby, three times a day, and merges each employer's duplicate postings
by requisition ID or apply URL. **12,000+ open listings across 1,000+ companies** on 13 December 2026.
A rules-based job classifier is gated in CI at 100% precision and 99.3% recall on a labelled benchmark,
and a CI restore drill checks the encrypted daily backups.

### [GWiz](https://github.com/yashkumarvaibhav/GWiz) — LLM assistant for Google Workspace · [trygwiz.live](https://trygwiz.live) (invite-only)

Python · FastAPI · LangGraph · React · TypeScript · SQLite · Google Workspace APIs

An LLM assistant for Gmail, Calendar and Drive that holds every change for the user's approval.
LangGraph plans checkpoint mid-plan while a change waits for a decision; models fall back from a
Gemini pool to OpenRouter and Groq; Google sign-in asks for a 24-scope least-privilege list. **970+
backend tests at 80% coverage** and 170+ Playwright browser tests run in GitHub Actions on every push.
It runs on an Oracle Cloud VM behind a Cloudflare Tunnel. The same backend, with an earlier interface,
served a campus pilot of about 30 IIIT-Delhi faculty members and PhD students until October 2026.

### [Sentinel](https://github.com/yashkumarvaibhav/sentinel) — observability platform that detects service faults during traffic surges

Python · FastAPI · Redpanda (Kafka API) · ClickHouse · PostgreSQL · OpenTelemetry · Kubernetes

Decomposes traffic surges into baseline, event-explained and unexplained load. It **caught all 20
labelled symptoms on four held-out injected-fault captures**, and a deterministic four-check verifier
gates dry-run remediation: **zero false actions on two held-out quiet-day replays**. OpenTelemetry data
streams through Redpanda into ClickHouse, committing each offset only after a store or dead-letter
write; 1,000+ unit, property and replay tests.

### [Business entity resolution](https://github.com/yashkumarvaibhav/ml-challenge-2026-er) — Amazon ML Challenge 2026

Python · PyTorch · Hugging Face Transformers · LightGBM

Matches business records across three noisy sources for 1.7M test entities. Dense retrieval with a
fine-tuned multilingual bi-encoder behind an IVF index, plus exact keys, halved candidates to 25 per
entity while holdout pair recall rose to 99.7%; LightGBM, a cross-encoder and LoRA-tuned Qwen2.5 then
reached **0.991 macro F0.5 on an untouched holdout half**.

### [Job Pilot](https://github.com/yashkumarvaibhav/job-pilot) — job-search CRM and outreach engine · [live](https://jobpilot.yashkumarvaibhav.me)

TypeScript · Next.js · SQLite · Drizzle ORM · Gmail API

Links companies, contacts, opportunities, email threads and sequences in a 31-migration schema and
syncs Gmail replies through the history API. Automated follow-ups wait on a thread-proof stamp, so a
Gmail history gap never releases a send. Authentication is built from Node crypto primitives, with
sessions stored only as SHA-256 digests and mandatory TOTP. **900+ tests.**

### [Deletion-audit LLM agent](https://github.com/yashkumarvaibhav/hackerrank-orchestrate-october26) — HackerRank Orchestrate, October 2026

Python · Gemini · Mistral · Groq · Cerebras · SQLite · OCR

A solo 24-hour build that audits 518 data-deletion requests across logs, SQL snapshots, PDFs and
screenshots. A read-only investigator model gets six function-calling tools and JSON-schema outputs;
code accepts a proposed fact only after source, identity and cutoff-time checks. **100% status
accuracy and 94.9% unordered step F1** on 32 labelled public samples, and the full run replays byte
for byte with no API keys.

### [Gut microbiome disease prediction with ELECTRA](https://github.com/yashkumarvaibhav/DL-HumanGutMicrobiome)

Python · PyTorch · Hugging Face Transformers · scikit-learn

Pretrained ELECTRA transformers from scratch on 16,721 gut-microbiome samples from 129 studies,
treating species as tokens. Within-study AUROC of 0.85 **fell to a mean 0.63 under leave-one-study-out
evaluation**, exposing the study batch effects a single split hides.

### More

| Project | What it shows |
| --- | --- |
| [Ad budget-allocation LLM agent](https://github.com/yashkumarvaibhav/hackerrank-orchestrate-december26) | HackerRank Orchestrate, December 2026: plans ad budgets for 500 requests from SQLite data, images and video, with schema-validated outputs, exact arithmetic and an LLM-judge evaluator |
| [VajraKavach](https://github.com/yashkumarvaibhav/VajraKavach) | Security-hardened networking platform: browser-side E2EE, TOTP, a tamper-evident audit log; best defence of 25 teams in class penetration testing (1 of 45 attack reports valid) |
| [CoExist Alert](https://github.com/yashkumarvaibhav/CoExist-Alert) | Team GitBoosters' Code with Cisco 2026 entry: real-time wildlife early warning with live Webex dispatch, simulated sensors and 280 unit tests |
| [TradeVault](https://github.com/yashkumarvaibhav/TradeVault) | Trading journal with a seeded, deterministic Monte Carlo risk simulator, Kelly sizing and 150+ unit tests |

## Technical focus

| Area | Technologies |
| --- | --- |
| Languages | Python, C++, Go, Java, TypeScript, SQL |
| Backend and distributed systems | FastAPI, Spring Boot, Node.js, REST APIs, Kafka/Redpanda, stream processing, concurrency |
| Data and infrastructure | PostgreSQL, ClickHouse, SQLite, Docker, Kubernetes, OpenTelemetry, Azure, Cloudflare Workers, GitHub Actions |
| ML and LLM systems | PyTorch, Hugging Face Transformers, LightGBM, LoRA fine-tuning, LangGraph, tool calling, structured outputs, LLM evaluation |
| Testing | pytest, Vitest, Playwright, property-based testing, deterministic replay |

## Recognition

- **Code with Cisco 2026:** finalist, top 75 of ~30,000 (top 0.3%); Gold Flag Challenge winner in the Finale
- **Amazon ML Challenge 2026:** led a four-person team to the Top 50 of 32,000+ teams (top 0.2%)
- **HackerRank Orchestrate 2026:** rank 54 of 4,094 (top 1.4%), building an AI agent in a 24-hour solo hackathon
- **Naukri Engineers' Ring of Honour 2026:** All India Rank 8 in Round 2, with a one-semester fee scholarship
- **Codeforces Expert:** rating 1860, top 3.3% of rated users · 700+ problems solved across LeetCode, Code360 and takeUforward
- **Amazon ML Summer School 2026:** selected, top 3,000 of 134,421 registrants (top 2.3%)

Open to software engineering, backend and machine-learning roles anywhere in India, available
immediately: [yashkumarvaibhav.official@gmail.com](mailto:yashkumarvaibhav.official@gmail.com)
