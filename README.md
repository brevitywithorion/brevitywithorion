# Orion Wills

AI operations builder and operator. About 15 years leading teams, now focused on multi-agent workflow orchestration, guardrails, approval gates, human-in-the-loop review queues, secret containment, and operational reliability.

I build and run AI agent workflows in Python, TypeScript, and SQL where every external action is gated, logged, and reversible, and every pipeline can be replayed offline against an answer key.

- Portfolio: [orionwills.com](https://orionwills.com)
- Project log (scope, struggles, outcomes): [orionwills.com/projects](https://orionwills.com/projects/)
- LinkedIn: [linkedin.com/in/orion-wills](https://linkedin.com/in/orion-wills)

## AI Operations and Agent Infrastructure

- **[multi-business-ai-ops-demo](https://github.com/brevitywithorion/multi-business-ai-ops-demo)** ([live demo](https://orionwills.com/ops-demo/)): Multi-business AI ops triage across three sample companies. Joins Google Workspace and Zoho CRM, recovers from failed CRM tool calls, logs telemetry, and routes every outbound action through a human approval queue.
- **[agent-ops-kit](https://github.com/brevitywithorion/agent-ops-kit)** ([overview](https://orionwills.com/agent-ops-kit/)): Five-role AI agent pipeline with policy guardrails, an answer-key eval harness, and deterministic offline replay.
- **[tokensheath](https://github.com/brevitywithorion/tokensheath)**: Local credential broker for AI agents in TypeScript so models and agent loops can call authenticated tools without ever seeing raw API keys or secrets.
- **[context-transfer-skill](https://github.com/brevitywithorion/context-transfer-skill)**: Persistent-memory context refresh workflow designed to prevent context rot across long-running agent sessions.

## Operations Tooling, Data Pipelines, and Civic Work

- **[bellhaven-crm-sync](https://github.com/brevitywithorion/bellhaven-crm-sync)**: Production-style website-to-CRM sync in Python with scraping, record matching, a human review queue for ambiguous matches, and idempotent daily runs.
- **[transit-gaps-kit](https://github.com/brevitywithorion/transit-gaps-kit)**: Town-agnostic Python toolkit for measuring public transit service-span and access gaps, built for community developers.
- **[lawrence-vpa](https://github.com/brevitywithorion/lawrence-vpa)**: 3D value-per-acre parcel map of Lawrence, KS built from 2026 Douglas County Appraiser public records.
- **[brevitas-demos](https://github.com/brevitywithorion/brevitas-demos)** ([live](https://brevitas.pages.dev)): One-page web templates and local business demo sites built for Lawrence, KS trades.

## Open Source and Background

- **Open-source contributions:** 110 merged pull requests across external open-source repositories (Python, Go, TypeScript, and data pipelines).
- **Operations and data background:** About 15 years leading teams. Previously helped design a risk-based collections model across ~50k delinquent accounts at Conn's HomePlus (combining credit score and payment history into repay-probability buckets), and built Python/AWS data engineering pipelines at Quickpath after completing Codeup's data science program.
