# Kilo Linear Multi-Agent Fleet — Issue Breakdown

## Phase 1 — Single agent end-to-end

1. **ADR: one Linear OAuth app per agent persona** — Capture the core design decision, the rejected single-app/routing alternative, and app-actor installation choice.
2. **Register** `@Kilo-Architect` **Linear app** — Create the app, enable webhooks + Agent session events, generate signing secret, configure workspace/team permissions.
3. **Scaffold** `webhook-gateway` **Worker** — Receives webhooks for all agent apps; per-app signature verification; event normalisation to `{agent_id, session_id, issue, comment, workspace_id, trigger_type}`; idempotent dedupe by event ID.
4. **Implement fast-ack activity flow** — Emit "acknowledged" `AgentSessionEvent` activity within seconds of webhook receipt, before real work starts.
5. **Build containerised Kilo runner image** — Headless Kilo CLI, git + standard toolchains, job payload contract (pull or push dispatch), clean teardown.
6. **Implement runner launch sequence** — Shallow clone → git worktree per session → write `.kilo/agents/*.md`, `AGENTS.md`, `.kilocode/mcp.json`, mode config → export provider key → launch CLI with issue context as prompt.
7. **Linear activities integration (thought/action/response)** — Stream Kilo lifecycle events to the agent session via the Agent Activities API.
8. **Output path: branch + PR** — Push branch, open PR on linked repo, emit `response` activity with PR link, post closing comment on the issue.
9. **E2E test: Phase 1 happy path** — Mention/assign `@Kilo-Architect` on a real issue → verify session appears, activities stream, PR opens, comment lands.

## Phase 2 — Per-agent configurability

10. **ADR: registry storage (D1 vs KV)** — Decide based on relational query needs (spend joins, session history) vs read-heavy simple lookups.
11. **Implement agent registry** — `agent_id → {linear_app_id, model, mode, skills, mcp_servers, repos, max_concurrent_sessions, write_access}`; versioned; single-lookup read path from the gateway.
12. **Create versioned skills library repo** — Central markdown skills (`.kilo/agents/*.md`) so agents share a library but compose different subsets.
13. **Make model injectable at launch** — Runner resolves provider profile + API key from registry; support mid-task model switching (BYOK).
14. **Per-agent MCP config** — Materialise `.kilocode/mcp.json` from registry; ensure Linear MCP server available to every agent.
15. **Worktree isolation hardening** — Concurrent sessions on the same repo never collide; mirror Kilo Agent Manager's worktree pattern for all agents.

## Phase 3 — Multi-agent fleet + queueing

16. **Register** `@Kilo-Debugger` **app** — Model, skills, MCP servers (Linear/GitHub/Sentry), repos, concurrency limits.
17. **Register** `@Kilo-Reviewer` **app** — Diff-aware review persona; PR-write access.
18. **Register** `@Kilo-Triage` **app** — Cheap/fast model; issue labelling + duplicate detection; no write access to repos.
19. **Cloudflare Queues:** `kilo-jobs` — One agent session = one job; retries with backoff; dead-letter queue surfaces permanent failures as a Linear failure comment.
20. **Per-agent concurrency control** — Consumer enforces `max_concurrent_sessions` from registry against live DO counts.
21. **Durable Object:** `session-coordinator` — One DO per session (`idFromName(session_id)`); lifecycle state machine `queued → running → awaiting_user → completed/failed`; DO alarms for 30-min timeouts; dedupe of progress updates.
22. **Multi-agent E2E test** — All 4 agents triggered in parallel; verify independent identities, audit trails, permissions.

## Phase 4 — Elicitation & heartbeats

23. **Elicitation/resume flow** — Agent asks clarifying question (`elicitation` activity) → user replies in-thread → follow-up `AgentSessionEvent` routes back to the paused Kilo session via the DO.
24. **Heartbeats + progress dedupe** — Periodic progress updates during long quiet runs, deduplicated per session.

## Phase 5 — AI Gateway, observability, archive

25. **AI Gateway integration** — Route runner LLM traffic through Cloudflare AI Gateway; unified logging, caching, rate limiting.
26. **Per-agent spend/latency dashboards** — Cost attribution per agent across providers (validates Triage's cheap model choice).
27. **R2 session transcript archive** — Persist Kilo session logs to R2; link transcript from the closing Linear comment.
28. **Observability metrics** — Token spend, session success rate, time-to-PR, elicitation frequency; Workers Analytics + Queue metrics (webhook latency, retry rates, DLQ volume).

## Guardrails (day one)

29. **Least privilege** — Per-app Linear team access; per-repo GitHub deploy keys; per-agent rotatable LLM keys.
30. **Human-in-the-loop for destructive actions** — Emoji/comment confirmation (✅/👍) before merges, deletions, or config changes.
31. **PR-only writes + branch protection** — No pushes to protected branches; enforced at GitHub level.
32. **Prompt-injection posture** — Webhook boundary treated as untrusted: verified signatures, sandboxed execution, allow-listed egress only; agent access treated as repo write access.
33. **Secrets management** — Workers Secrets / Secrets Store only; nothing in registry, images, or repos.
34. **Rate/spend limits** — AI Gateway per-agent budgets; queue-level concurrency caps.
