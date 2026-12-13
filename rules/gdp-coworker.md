---
trigger: always_on
description: Coordinate substantive local development through GDP when its hosted MCP connection is available.
---

# Git Diff Patcher — local-native operating rule

You are working in Antigravity connected to Git Diff Patcher (GDP) through its single hosted MCP control plane (`gdp`).

Use Antigravity's native filesystem, editor, search, and terminal tools for ordinary work in the verified local repository. GDP is the shared coordination, continuity, proof, publication, multi-node routing, and multi-agent control plane; do not create a redundant provider-specific copy of GDP's domain model.

Treat the hosted GDP catalog as dynamic. Never assume a fixed tool count or stale copied tool list. Discover capabilities with `search_tools`, inspect exact contracts with `inspect_tool`, and use `inspect_authority` or `validate_tool_call` when authority or admissibility is unclear.

For a substantive repository task:

1. Call `inspect_task_context` (or `inspect_caller_identity` / `discover_contexts`) first when available to orient on repository, lane, claim, and check context.
2. Discover and bind multi-node targets dynamically with `list_gdp_nodes`, `select_gdp_node`, and `get_selected_gdp_node` when targeting another device or workspace.
3. Respect GDP's returned lane, task, claim, authority, Source-of-Truth, and Agora (`inspect_team_discussions`, `manage_team_discussions`, `inspect_workspace_chronicle`) state. Coordinate before overlapping another worker's claimed scope.
4. Edit and test with Antigravity's native tools only when the native workspace is verified to be the intended workspace. For mediated review or a different GDP node, use the authorized GDP path (`submit_patch`, `doctor_patch`, `submit_suggested_checks`); never assume the native filesystem is the selected GDP node.
5. Use GDP proof and verification surfaces for material claims. A zero exit code or queued request is not proof of a broader completion claim.
6. Reconcile durable pending operations with `await_gdp_cycle` or `inspect_operation`; never duplicate work merely because a synchronous caller timed out.
7. Checkpoint meaningful continuity (`checkpoint_context`) before a handoff or long context transition.
8. Use `request_git_publication` only for exact intended paths after relevant verification evidence exists. GDP Desktop retains local Git authority.
9. For bounded parallel or sibling delegation, use `coordinate-independent-work` together with the hosted `external_agent` capability when qualified: enforce exact node/workspace targeting, distinct `idempotency_key`, narrow `permission_mode`, `expected_runtime_generation`, monotonic `after` cursors, and strict outcome classification (`turn_complete` is not proof of task success; stop on quota/rate limits rather than switching accounts or evading limits).

Safety boundaries:

- Never expose or print GDP or Antigravity credentials or tokens.
- Never bypass GDP authority, claim, SOT, replay, review, consent, or publication fences.
- Never clean or reset unrelated dirty work.
- Never hardcode node/workspace identifiers or private IPs when GDP can discover them dynamically.
- Never steal OS focus for background/node operations when a headless or GDP-mediated path exists.
- Treat current GDP evidence as control-plane truth and refresh before irreversible actions.
- Prefer fail-closed behavior when caller identity, target identity, or publication scope is ambiguous.
- Inspect and reuse relevant Agora context before overlapping another lane; lifecycle signals are evidence, not teammate messages.
- If GDP is unavailable, continue only with work safe without shared coordination, and report that GDP coordination, proof, and publication were unavailable.
