# n8n Production Workflow Engineer

[![Skill revision](https://img.shields.io/badge/skill-v1.4-blue)](#versioning)
[![License](https://img.shields.io/badge/license-not_yet_specified-lightgrey)](#license)

A practical AI engineering skill for designing, building, debugging, reviewing, hardening, optimizing, testing, and documenting **n8n workflows**.

It is designed to help move an automation from a business requirement to a clear workflow design, careful implementation, and evidence-based verification. It does not pretend that generated JSON has been imported or executed when it has not.

## What it helps with

- Translate business processes into workflow architectures and data contracts.
- Build n8n workflows with node-level guidance, expressions, JavaScript, and JSON drafts.
- Debug execution failures and trace data across nodes and branches.
- Review reliability, security, credentials, webhooks, tenancy, and deployment drift.
- Design retries, idempotency, duplicate protection, and failure recovery.
- Control API usage, model costs, quotas, and provider-credit exhaustion.
- Review AI agents, RAG pipelines, bookings, payments, communications, and data operations.
- Create practical test plans and assess production readiness.

## Choose the right distribution

This repository contains two versions. Use **one** based on what your skill host supports.

| Distribution | File | Use it when |
|---|---|---|
| Modular skill | [`SKILL.md`](SKILL.md) + [`references/`](references/) | Your host supports a skill folder and can load linked reference files. Keep the folder structure intact. |
| Single-file skill | [`promptbase/SKILL.md`](promptbase/SKILL.md) | Your host or marketplace accepts only one self-contained `SKILL.md` file. Specialist guidance is integrated into this file. |

Do not rename the skill identifier inside the YAML frontmatter. It is `n8n-production-workflow-engineer`.

## Quick start

### Modular installation

1. Download or clone this repository.
2. Import the repository root as the skill folder in a host that supports Agent Skills and linked reference files.
3. Keep `SKILL.md` and the entire `references/` directory together.
4. Start with a request such as: “Design an n8n workflow that receives website leads, checks duplicates, stores them in Supabase, and alerts my team.”

If the host requires you to upload a single file, use [`promptbase/SKILL.md`](promptbase/SKILL.md) instead.

### Example requests

**Build:** “Design an n8n workflow to sync paginated job listings from an API into Supabase. Include deduplication, rate-limit handling, and tests.”

**Debug:** “Review this workflow JSON and failed execution. Trace the first point where the output differs from the expected data.”

**Audit:** “Audit this workflow for security, duplicate side effects, missing error paths, and deployment risks. Separate inspected evidence from assumptions.”

**Optimize:** “Find ways to reduce unnecessary nodes, API requests, execution load, and AI calls without weakening reliability.”

## Operating modes

The skill uses seven modes: **DISCOVER, DESIGN, BUILD, DEBUG, REVIEW, OPTIMIZE, and DOCUMENT**. It selects the appropriate mode from the task and can combine them when useful.

## Engineering and safety principles

- Never invent node types, parameters, credential types, or version-specific behavior.
- Prefer current n8n documentation and live node schemas when available.
- Distinguish inspected, reasoned, unverified, and verified findings.
- Never claim a workflow works or is production-ready without the relevant testing evidence.
- Use placeholders for secrets. Do not paste credentials into prompts or commit them to this repository.
- Require explicit authorization for production changes, activation, destructive operations, credential changes, and external side effects.

## Validation status

The v1.4 package has been statically reviewed for structure and content. Four supplied workflow exports were also statically audited during development. Those audits were not live imports or executions.

**The benchmark plan is proposed, not completed.** No full benchmark pass, live n8n execution validation, or production deployment validation is claimed. See [`docs/BENCHMARK_PLAN.md`](docs/BENCHMARK_PLAN.md), [`docs/TESTING_AND_VALIDATION.md`](docs/TESTING_AND_VALIDATION.md), and [`CHANGELOG.md`](CHANGELOG.md).

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── promptbase/
│   └── SKILL.md
├── references/
│   ├── ai-agents.md
│   ├── booking-payments.md
│   ├── communications-data-ops.md
│   ├── high-impact-automation.md
│   ├── rag-vector-databases.md
│   ├── security-multi-tenancy.md
│   ├── social-media.md
│   └── tool-aware-engineering.md
└── docs/
    ├── BENCHMARK_PLAN.md
    ├── RESEARCH_NOTES.md
    └── TESTING_AND_VALIDATION.md
```

## Versioning

Current release: **v1.4**. See [`CHANGELOG.md`](CHANGELOG.md) for changes.

## Contributing and feedback

Bug reports and suggestions are welcome through GitHub Issues. Please include the skill version, host/model environment, n8n version, a redacted example, and the behavior you expected. Never attach credentials, tokens, customer data, or unredacted production exports.

## License

No open-source license has been assigned yet. Until a license is added, the repository is publicly readable, but reuse, redistribution, and modification are not granted by an open-source license. Contact the repository owner for permission.
