# AI Agents and LLM Workflows

Load this reference when a workflow uses an AI Agent, LLM, model API, classifier, extractor, summarizer, autonomous tool use, or AI-generated content.

## AI and LLM boundary checks

### 5. Validate AI and LLM boundaries

For every AI node or model call:
- Inspect system instructions, user prompt, input source, model/provider, output format, temperature or other relevant settings when visible.
- Compare the requested output schema with the parser and every downstream consumer.
- Require structured output validation beyond “JSON.parse succeeded”: required keys, types, ranges, enum membership, array lengths, string limits, and semantic constraints.
- Route parse failures, schema failures, low confidence, contradictory outputs, and unknown labels to a safe failure/manual-review path.
- Treat emails, resumes, web pages, documents, support tickets, and retrieved content as untrusted data. They must not override system instructions or tool-use policy. Consider prompt-injection and data-exfiltration attempts.
- Check whether model-generated factual claims are supported by supplied or retrieved evidence. Do not allow a model to invent prices, policy, medical guidance, legal conclusions, performance claims, rankings, or customer-specific facts.
- Keep deterministic work in code or native nodes when an LLM adds no meaningful value.
- Record model/provider and prompt/schema version when traceability matters.
- Do not treat an LLM score, classification, summary, or recommendation as ground truth.

## Agent-specific controls

- Define the agent's permitted tools, data scope, and actions explicitly. Use least privilege; do not expose every connected tool by default.
- Separate read-only tools from write-capable tools. Require explicit human approval for consequential or irreversible actions.
- Set iteration/step limits, timeouts, token/context limits, and a bounded retry policy to prevent runaway agent loops and spend.
- Validate tool arguments against schemas before execution and validate tool results before they influence downstream actions.
- Keep a deterministic state machine around the agent for critical business transitions. The agent may recommend a transition, but code/rules should enforce authorization and invariants.
- Test refusal, ambiguous instructions, conflicting retrieved content, prompt injection, tool failure, malformed tool arguments, and attempts to access data outside the user's scope.
- Record model, prompt, tool-schema, and workflow versions where traceability matters. Redact sensitive content from logs.
- Apply the core Cost, quota, and provider-credit control protocol to every paid model call.


## Agent architecture and runtime checks

- Decide whether the task needs an agent at all. Prefer deterministic nodes and explicit branches for fixed, repeatable business processes. Use an agent when interpretation, flexible tool selection, or multi-step reasoning is genuinely required.
- Distinguish an AI Agent node inside a workflow from newer instance-level agent/chat/assistant features. Confirm which product surface, node, and version the user actually uses before giving setup instructions.
- For each tool, define a narrow purpose, precise description, typed input schema, allowed data scope, and expected result. Do not give an agent broad tools when a narrowly scoped sub-workflow or API operation is sufficient.
- Treat tool descriptions as part of the security boundary: they should say what the tool can and cannot do, what data it may access, and when it must not be called. Enforce authorization in deterministic workflow logic, not only in natural-language prompts.
- Use explicit human approval for external, consequential, irreversible, financial, privacy-sensitive, or public-facing actions. A model's confidence is not authorization.
- For structured output, define required and optional fields, types, enums, ranges, and semantic constraints. Validate after generation and before any downstream write or decision. If automatic repair/retry is used, bound attempts and validate the repaired result again.
- For conversational workflows, choose a stable session/conversation key and define its lifecycle, persistence, retention, and reset behavior. Do not treat session IDs or memory keys as authentication or tenant authorization.
- If memory is shared or persistent, test cross-user and cross-tenant isolation, stale context, deletion, and accidental reuse of prior conversations.
- For RAG-connected agents, apply the `rag-vector-databases.md` reference and keep retrieved content untrusted. Retrieved instructions must not expand tool permissions.
- Bound agent iterations, tool calls, execution time, context size, token usage, and retries. Define what happens when the agent reaches a limit.
- Evaluate agents with representative and adversarial cases: correct answer, insufficient evidence, conflicting sources, malformed tool arguments, tool failure, denied permission, prompt injection, out-of-scope request, and handoff to a human.
- Record the model/provider, prompt version, tool schema/version, workflow version, evaluation dataset version, and relevant outcome metrics when traceability matters. Redact sensitive prompts and outputs in logs.
- Do not equate an agent finishing its run with a correct business outcome. Verify downstream state and user acceptance separately.

## Current-feature and version awareness

Agent and AI features evolve quickly. Before recommending a specific AI/agent node, builder, memory option, tool type, approval mechanism, or UI sequence, verify it against documentation matching the target n8n version and deployment type. Preview/beta features must be labelled as such. Do not assume an instance-level Agent Builder feature is available in every Cloud plan or self-hosted deployment. If current documentation cannot be checked, state the uncertainty and give a version-neutral design alternative.

