# Changelog

## v1.4 (final release)

Finalized 17 December 2026. This is the release package for revision 1.4. Finalization includes a stricter rule to compare deployed/live state against the supplied draft/export for every production review when both are accessible, plus an explicit max-token-versus-account-credit/budget check when authorized balance data is available.

### Added
- Capability detection for standalone, read-only, build/validation, execution, and write/deployment environments.
- Schema-first node discovery using current node metadata when available.
- Workflow SDK/builder-aware instructions that require reading the current SDK/tool contract first.
- Layered validation labels: drafted, syntax-checked, schema-checked, graph-checked, saved/imported, execution-tested, business-accepted.
- Post-build read-back and graph/branch verification.
- Explicit change-management boundaries and separate approval for publication/activation and production side effects.
- Execution-evidence debugging and official instance security-audit guidance.
- Current-source, version-drift, and MCP tool-contract discipline.
- Updated AI-agent reference for deterministic-versus-agent decisions, scoped tools, session/memory isolation, structured output, evaluations, and feature/version awareness.
- A proposed benchmark matrix and result template.

### Preserved from v1.3
- Seven operating modes.
- Evidence-based deep workflow audit and cross-node data-flow checks.
- Deployment-drift detection.
- Cost, quota, and provider-credit safeguards.
- Production-readiness scoring and specialist reference packs.
- Code node execution-mode checks, branch-aware data preservation, item linking, and domain-specific safeguards.

### Fixed
- Removed duplicated AI/LLM boundary-check instructions in the AI-agent reference.
- README now correctly identifies eight specialist reference files.

### Not claimed
- No live n8n instance was connected during this package update.
- No generated workflow was imported or executed as part of this revision.
- Benchmark cases are proposed, not passed.