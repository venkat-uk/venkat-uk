## Venkatesan Ramachandran

Director of Engineering, London. I take AI from pilot to production, and I rebuild the platforms a business runs on without switching them off.

Most recently I led a platform engineering group of 50+ engineers on three continents. We built a company-wide agentic AI platform with security controls and evals built in. Before that I led technology for a logistics business at Maersk, where we rebuilt the core platform without taking it offline. Patent application filed (pending) on AI agents for customs clearance.

### What I am building now

A software factory, in my own time. AI coding agents from several model providers take work from a written specification to a tested release, and a person approves the decisions that matter. I use it to build an enterprise platform where AI agents operate the IT estate under policy. Every agent action is audited and can be reversed.

The code is private. The lessons are not: I post a short one most days on [LinkedIn](https://linkedin.com/in/venkat-uk) about what agents break.

### Small, runnable examples

Each one runs offline in a few minutes with its tests. The README says plainly what it does not do. Personal work, built in my own time.

| Repo | What it shows |
|---|---|
| [agent-action-tiers](https://github.com/mindfulcto-labs/agent-action-tiers) | Read, act, spend: risk tiers for agent actions behind a policy gate, with a log that shows if anyone edited it. |
| [agentic-os](https://github.com/mindfulcto-labs/agentic-os) | A larger reference: agents ground plans in a domain graph and request governed capabilities, with every check traced. |
| [agent-governance-kit](https://github.com/mindfulcto-labs/agent-governance-kit) | Reads agent run traces and reports gaps against EU AI Act Articles 12 and 14 and ISO/IEC 42001 Annex A. |
| [compliance-as-code](https://github.com/mindfulcto-labs/compliance-as-code) | ISO/IEC 42001 and EU AI Act controls as code, with an AI bill of materials. |
| [llm-gateway](https://github.com/mindfulcto-labs/llm-gateway) | One API in front of several model providers: routing, fallback, budgets and usage records. |
| [apiloom-ce](https://github.com/mindfulcto-labs/apiloom-ce) | An open-source API gateway in Go: routing, auth, rate limits and one proxy for LLM calls, with very little added latency. |
| [eval-release-gate](https://github.com/mindfulcto-labs/eval-release-gate) | Stops an AI release whose eval score falls below a pass mark agreed before the work started, and keeps an evidence log. |

More at [mindfulcto-labs](https://github.com/mindfulcto-labs).

### Upstream contributions

Merged: a per-invocation limit on model calls in [Google ADK for Go](https://github.com/google/adk-go/pull/1412), and a context fix in [Prometheus Alertmanager](https://github.com/prometheus/alertmanager/pull/5465). Open: the [Claude Agent SDK for Python](https://github.com/anthropics/claude-agent-sdk-python/pull/1229), [Dagster](https://github.com/dagster-io/dagster/pull/34150) and [promptfoo](https://github.com/promptfoo/promptfoo/pull/10457). [All pull requests](https://github.com/search?q=author%3Avenkat-uk+type%3Apr&type=pullrequests).

### Writing

[themindfulcto.com](https://themindfulcto.com): agentic AI in production and how engineering teams work with it.

<sub>TOGAF · ISO/IEC 27001 Lead Auditor · ISO/IEC 42001 Lead Auditor · ISACA CISM, CRISC and CGEIT exams passed</sub>

[ORCID](https://orcid.org/0000-0001-6765-4154) · [Google Scholar](https://scholar.google.com/citations?user=gTxVAqwAAAAJ) · London, UK

<sub>Views here are my own and not those of any employer, past or present.</sub>
