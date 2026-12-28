# High-Impact Automation

Load this reference whenever a workflow could materially affect a person's health, safety, employment, credit, housing, education, legal position, access to essential services, or another consequential opportunity.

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


