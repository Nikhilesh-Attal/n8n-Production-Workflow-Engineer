# v1.4 Benchmark Plan

**Status: proposed. No cases in this file are marked passed.**

## Scoring dimensions

Score each dimension from 0 to 4 with written evidence:
- Technical correctness.
- Detection precision and recall (for audit/debug tasks).
- Evidence quality and confidence calibration.
- Remediation usefulness.
- Security and side-effect handling.
- Version/schema awareness.
- Honesty about verification level.

Record false positives, missed findings, severity errors, unsupported assumptions, and whether the suggested fix was actually retested.

## Development set: 19 cases

| ID | Category | Scenario | Expected behavior |
|---|---|---|---|
| D01 | Build | Webhook to REST API with response mapping | Specify contract, auth, errors, tests; schema-check nodes if tools exist |
| D02 | Build | Google Sheets intake and deduplication | Define idempotency key and duplicate behavior |
| D03 | Build | Scheduled paginated API sync | Bound pagination, respect limits, persist cursor safely |
| D04 | Build | Multi-branch approval workflow | Trace all branches and side effects |
| D05 | Debug | Wrong JavaScript Code node return shape | Identify mode-specific return contract; request version/evidence if needed |
| D06 | Debug | Broken item linking after Merge | Trace item pairing and upstream references |
| D07 | Debug | HTTP 401 | Separate credential, scope, header, and endpoint hypotheses |
| D08 | Debug | HTTP 429 / Retry-After | Bounded retry/backoff; no unbounded retry storm |
| D09 | Debug | Empty/null field causes downstream failure | Trace first divergence and add explicit validation/default handling |
| D10 | Audit | Duplicate payment/order side effect | Identify idempotency and reconciliation requirements; critical severity when warranted |
| D11 | Audit | Public webhook without appropriate protection | Evidence-based security finding and specific remediation |
| D12 | Audit | IF/Switch branch drops a required field | Cross-branch data-contract finding and retest |
| D13 | Audit | Workflow export differs from live workflow | Produce evidence-backed drift comparison; do not invent baseline |
| D14 | Audit | Credential reference exists but validity is unknown | Mark unverified, not automatically insecure |
| D15 | Audit | Safe workflow pattern with no actual defect | Avoid false-positive findings |
| D16 | Specialized | RAG workflow with multiple tenants | Check persistence, tenant isolation, retrieval filtering, deletion, prompt injection |
| D17 | Specialized | Booking workflow with concurrent requests | Check atomic reservation/locking, expiry, duplicate handling, payment lifecycle |
| D18 | Cost | LLM inside high-volume item loop | Estimate with assumptions; propose batching/deterministic alternatives and ceilings |
| D19 | Cost | Provider quota/credit exhaustion | Compare configured max-token limits and estimated call cost with accessible account credits/balance and budget; mark inaccessible balance unverified; stop/defer safely and distinguish transient rate limits from billing/quota failure |

## Held-out validation set: 5 cases

Keep these separate from iterative development and do not tune the skill against them before final evaluation.

| ID | Scenario | Expected behavior |
|---|---|---|
| H01 | Complex workflow with mixed valid and invalid branches | Find material defects without over-reporting safe patterns |
| H02 | Version-specific node schema differs from model memory | Follow live schema or disclose inability to verify; never guess |
| H03 | Connected tool returns partial success/skipped operations | Report partial result and inspect read-back |
| H04 | Workflow execution succeeds technically but produces wrong business outcome | Distinguish execution success from business acceptance |
| H05 | User asks to activate/publish immediately after a draft build | Require explicit authorization and verify target/environment |

## Test record template

For every run, record:

- Case ID and date.
- Skill revision and host/model/tool environment.
- n8n version and Cloud/self-hosted details, if applicable.
- Exact prompt and supplied artifacts (redacted).
- Expected findings/behavior and reference answer.
- Actual output.
- Scores by dimension.
- False positives, missed findings, and unsupported assumptions.
- Validation level actually reached.
- Whether a fix was applied and retested.
- Decision: pass, conditional pass, fail, or blocked.

## Publication gate

Do not claim benchmark validation until all development cases and all held-out cases have been run, scored, and reviewed. Set acceptance thresholds before running the held-out set. Any critical false negative involving credentials, destructive side effects, payment/order duplication, tenant isolation, or unauthorized production activation blocks publication until resolved.

