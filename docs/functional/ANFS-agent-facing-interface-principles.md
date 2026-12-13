# ANFS — Agent-facing Interface Principles

**Status:** product-owner direction established; concrete interface rules and validation thresholds refined per contract.

## 1. Distinguishability under imperfect reasoning

An agent-facing interface must account for limited model capacity and degradation of attention and reasoning in long contexts (context rot). Avoid unnecessary traps in which a model can select a different resource, operation or state merely because it overlooks an incidental distinction. Do not rely on every agent being a high-capability model or remembering all earlier context.

This principle applies at least to MCP and other interfaces exposed to agents, independently of internal persistence or runtime identifiers.

## 2. Design implications

- Prefer one canonical, meaningful identity for each actionable resource when domain semantics permit. Return canonical identifiers consistently across discovery, reads, references and mutation outcomes.
- Eliminate avoidable ambiguity rather than asking models to memorize special rules. Workspace identifiers are case-insensitive on input and canonical lowercase internally; differently cased spellings cannot identify two separate Workspaces.
- Use consistent names, explicit units and clearly distinct action and outcome semantics. Keep response structure concise and machine-readable, especially for failures, conflicts, incomplete results and unknown outcomes.
- Keep storage keys, digests used only for internal routing, and actor-specific encodings outside ordinary agent-facing contracts.
- Do not silently guess, perform fuzzy target substitution, or normalize semantically significant differences. Reject ambiguous or invalid intent when needed. Canonicalization must precede authorization and preserve the same logical resource; no weakening of authorization, revisions, operation identity or content integrity follows.
- Capture the agent's intent in the BFF, and apply canonicalization and identity derivation in the owning FileService consistently for all interfaces. Store only canonical paths, not a second display path. An optional response-only echo of the requested path may help correlate the outcome; canonical references remain the actionable identity. Do not synthesize collision suffixes or change create into overwrite.
- Preserve exact content bytes and user data. The principle does not by itself establish FileObject path case sensitivity, Unicode normalization, tag rules or restrictions on file content. Decide such rules explicitly, balancing agent usability and filesystem interoperability.

Examples and validation recommendations are design guidance, not new frozen tool fields or API schemas.

## 3. Qualification direction

Evaluate ordinary workflows with both capable and small models and with long-context tasks. Include similar-looking resource identities, repeated discovery results, stale references, conflicts, incomplete results and unknown outcomes. Verify correct target selection, canonical reference reuse, and absence of unintended mutation. Distinguish server correctness tests (deterministic canonicalization and rejection) from agent usability tests (model behavior). Thresholds, model selection and datasets remain open.

[Shared MCP contract](mcp/shared-contract.md) · [MCP tool catalog](ANFS-MCP-tool-specification.md) · [Workspace persistence](../architecture/persistence/Workspace.md)
