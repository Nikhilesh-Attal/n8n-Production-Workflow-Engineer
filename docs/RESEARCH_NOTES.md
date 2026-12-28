# v1.4 Research Notes

**Checked:** 17 December 2026

These sources informed the v1.4 changes. They are implementation references, not a claim that every capability is available in every n8n version, plan, or host environment. Always verify against the user's installed version and live tool contract.

## Official n8n-maintained skill repositories

1. **n8n Skills repository, tool-aware routing and schema discovery**  
   https://github.com/n8n-io/skills/blob/main/skills/using-n8n-skills-official/SKILL.md  
   Informs capability routing, reading the current skill/tool contracts, searching for nodes, retrieving exact node types, validating node configuration, validating workflows, and reading saved workflows back after changes.

2. **n8n Workflow Builder skill**  
   https://github.com/n8n-io/n8n/blob/master/packages/%40n8n/instance-ai/skills/workflow-builder/SKILL.md  
   Informs the schema-first build sequence, exact node definitions, SDK-aware implementation, branch wiring checks, and post-build verification. This is a moving source; do not assume its current workflow or tool names are universal.

3. **n8n AI Nodes skill**  
   https://github.com/n8n-io/skills/blob/main/skills/n8n-ai-nodes-official/SKILL.md  
   Informs structured output, memory/session handling, RAG, tool use, and human review patterns.

4. **n8n skill-authoring guidance**  
   https://github.com/n8n-io/n8n/blob/master/.agents/skills/create-skill/SKILL.md  
   Informs keeping the always-loaded core concise, placing detailed specialist guidance in linked reference files, and verifying package structure.

## Official n8n documentation

5. **n8n documentation home**  
   https://docs.n8n.io/  
   Primary documentation index. Use the section and version relevant to the target instance.

6. **All executions**  
   https://docs.n8n.io/workflows/executions/all-executions/  
   Informs the distinction between reviewing actual execution history and diagnosing from static workflow exports.

7. **Security audit**  
   https://docs.n8n.io/hosting/securing/security-audit/  
   Documents instance security-audit paths and report categories. A security-audit report is not a penetration test or proof of complete security.

8. **Source control and environments**  
   https://docs.n8n.io/source-control-environments/create-environments/  
   Informs the need to distinguish development and production environments and handle promotion/deployment carefully.

9. **Referencing data in the UI**  
   https://docs.n8n.io/data/data-mapping/data-mapping-ui/  
   Supports careful handling of node references and data mapping. For exact item-linking behavior, consult the matching item-linking documentation for the target n8n version.

## Research limitations

- GitHub `main`/`master` pages are mutable. Pin a commit or release when a repeatable benchmark or customer implementation requires immutable source references.
- Official skills and tool catalogs evolve. A standalone skill cannot assume that the user's host exposes the same MCP tools or SDK.
- No live n8n instance, customer workflow, or connected MCP tool was used during this package update.
- The benchmark matrix in `BENCHMARK_PLAN.md` is proposed and has not been executed.

