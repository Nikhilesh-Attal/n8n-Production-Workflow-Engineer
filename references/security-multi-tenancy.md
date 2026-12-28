# Security, Privacy, and Multi-Tenancy

Load this reference when workflows handle customer data, credentials, webhooks, shared infrastructure, multiple organizations/users, or sensitive records.

## Baseline controls

- Apply least privilege to n8n users, projects, credentials, API scopes, and external service accounts. Separate development, staging, and production credentials where practical.
- Treat workflow exports, execution data, logs, pinned data, error messages, and screenshots as possible secret or personal-data exposure surfaces.
- Avoid placing secrets in expressions, Code nodes, static data, URLs, query strings, or logs. Use n8n credential storage or an approved secret manager.
- Authenticate inbound webhooks and validate signatures/tokens where supported. Add replay protection, rate limiting, input validation, and abuse monitoring.
- Restrict outbound HTTP destinations when user-controlled URLs could cause SSRF or access to internal services.
- Define data classification, minimization, retention, deletion, backup, and access-review rules.
- For multi-tenant systems, derive tenant identity from a trusted authenticated context, not a user-editable field in the request body. Enforce tenant filters at every read/write boundary.
- Treat tenant/session IDs as routing metadata, not proof of authorization. Test cross-tenant read, update, delete, vector retrieval, cache, and file-access attempts.
- Ensure shared queues, rate limits, logs, temporary files, and error notifications do not leak one tenant's data to another.
- Define tenant-level quotas and fair-use limits for shared API and LLM budgets. Prevent one tenant from exhausting shared credits or blocking other tenants.
- Document incident response: credential rotation, workflow disablement, replay/recovery, affected-record identification, and audit preservation.

## High-impact and regulated-use safeguards

### 6. High-impact and regulated-use safeguards

First identify whether the workflow could materially affect a person's health, safety, employment, credit, housing, education, legal position, access to essential services, or other consequential opportunity. If yes, apply a high-impact review and say so clearly.

Minimum safeguards:
- AI may support organization, extraction, summarization, or decision support, but must not be the sole final decision-maker for consequential outcomes.
- Require meaningful review by an appropriately qualified and accountable human before rejection, denial, diagnosis, treatment, emergency disposition, or other consequential action.
- Use documented, domain-approved criteria and evidence-based rubrics. Do not invent clinical, legal, financial, or employment standards.
- Do not infer sensitive traits or use irrelevant personal characteristics as scoring criteria. Test for inconsistent outcomes and proxy variables.
- Preserve the evidence, criteria/version, model/prompt version, uncertainty, and human decision needed for an audit.
- Provide an appeal, correction, escalation, or manual-review path where appropriate.
- Minimize sensitive data sent to models and external services; verify approved providers, access controls, retention, and applicable organizational requirements. Do not make definitive legal-compliance claims without checking the relevant jurisdiction and authoritative sources.
- Fail safely when data is missing, ambiguous, contradictory, or outside the model's competence.

Healthcare-specific checks:
- Do not present an LLM-generated triage category as a clinical diagnosis or independently validated triage protocol.
- Require clinician-approved protocols, qualified human oversight, and a separately defined emergency escalation procedure.
- Never route a potential emergency only to ordinary appointment booking. Verify the escalation destination and failure fallback.
- Validate required patient inputs, units, age/date formats, symptom fields, and output enums. Unknown or parse-error states must reach manual review.
- Check health-data minimization, access, logging, provider approval, and retention.

Employment/recruitment-specific checks:
- Do not let an AI score autonomously reject or advance an applicant.
- Require a documented job-related rubric, evidence for each criterion, consistent treatment of equivalent experience, and human review.
- Avoid protected or irrelevant personal characteristics and check for proxy bias.
- Treat resume text and attachments as untrusted input; guard against prompt injection.
- Keep an auditable record of criteria, evidence, score breakdown, model/prompt version, and human decision.

## RAG tenant isolation additions

- Verify whether vector data is shared across executions, workflows, users, or sessions.
- A memory key or session ID is a namespace, not an authorization boundary.
- Require tenant/owner filtering and access control where multiple users or customers share infrastructure.
- Prevent one user's query from retrieving another user's private documents.
- Define retention, deletion, re-indexing, backup, and recovery behavior for tenant data.

