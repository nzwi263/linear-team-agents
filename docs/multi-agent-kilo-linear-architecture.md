# Multi-Agent Kilo Code Fleet in Linear — Architecture on Cloudflare

**Author:** Nzwisisa Chidembo **Date:** August 2026 **Status:** Draft architecture proposal

---

## 1\. Objective

Develop a capability where several Kilo Code agents operate as first-class teammates inside Linear, where each agent:

* Uses a **different LLM model** (e.g. Claude Sonnet for debugging, a reasoning-optimised model for architecture work, a cheap fast model for triage).
* Carries **different skill definitions** (versioned markdown skills, custom modes, and per-agent MCP tool access).
* Is independently @-mentionable and assignable in Linear, with its own identity, permissions, and audit trail.

The stack is built on **Cloudflare** for the control plane (webhooks, routing, state, queueing) and **containerised Kilo CLI runners** for the execution plane.

---

## 2\. Core design decision: one Linear app per agent

Linear agents are installed as OAuth applications acting as **app actors** — the agent acts as the application itself rather than as an individual user, and appears in the workspace as an @-mentionable teammate \[1\]\[2\].

**Recommendation:** register **one Linear OAuth app per agent persona**, e.g.:

| Agent | Linear identity | Purpose |
| -- | -- | -- |
| `@Kilo-Architect` | App actor [nzwi263/risk-assessment-usdc-prod#1](https://linear.app/nzwisisa/review/docs-enhance-readme-with-badges-tech-details-and-troubleshooting-4484286fcc37) | System design, ADRs, planning |
| `@Kilo-Debugger` | App actor #2 | Bug triage, stack-trace analysis, fixes |
| `@Kilo-Reviewer` | App actor #3 | PR review, diff-aware comments |
| `@Kilo-Triage` | App actor #4 | Issue labelling, duplicate detection |

Each app gets its own identity, avatar, workspace/team permissions, and webhook signing secret. Users delegate work by assigning an issue or @-mentioning the specific agent — the interaction model Linear designed for \[2\]\[3\].

**Rejected alternative:** a single app with internal routing (by label or slash command). Cheaper to register, but muddies the UX, prevents per-agent permissioning, and collapses the audit trail into one identity.

For each app: create a new Application in Linear, configure it as a standard OAuth application, enable webhooks, and select **Agent session events** \[2\]. Agent sessions are created automatically when an agent is mentioned or delegated an issue; session state is visible to users and updates automatically from the agent's emitted activities — no manual state management is required \[2\]\[4\].

---

## 3\. Architecture overview

```
Linear workspace (N agent apps)
   │  AgentSessionEvent webhooks (per-app signing secrets)
   ▼
┌─────────────────────────────────────────────────────────┐
│                    CLOUDFLARE EDGE                       │
│                                                          │
│  Worker: webhook-gateway                                 │
│    • verifies per-app webhook signatures                 │
│    • dedupes / normalises events                         │
│    • immediate "acknowledged" activity back to Linear    │
│         │                                                │
│         ▼                                                │
│  D1: agent-registry                                      │
│    agent_id → { model, skills, mode, repos, permissions }│
│         │                                                │
│         ▼                                                │
│  Durable Object: session-coordinator (one per session)   │
│    • session state, elicitation resume, heartbeats       │
│    • dedupe of progress updates                          │
│         │                                                │
│         ▼                                                │
│  Cloudflare Queues: kilo-jobs                            │
│    • one Linear agent session = one job                  │
│    • per-agent concurrency limits                        │
│                                                          │
│  AI Gateway (optional): unified logging/caching of       │
│    LLM calls across providers, per-agent spend tracking  │
└─────────────────────────────────────────────────────────┘
         │  job dispatch (pull consumer or HTTPS push)
         ▼
┌─────────────────────────────────────────────────────────┐
│              KILO RUNNER POOL (execution plane)          │
│  Cloudflare Containers (or K8s/Fly if heavier builds)    │
│    • one container per session                           │
│    • git worktree isolation per session                  │
│    • .kilocode config + skills injected at launch        │
│    • Kilo CLI headless, model set from registry          │
└─────────────────────────────────────────────────────────┘
         │
         ├── Progress → Agent Activities API → Linear session
         └── Output   → PR on GitHub + closing comment on issue
```

Linear's own reference agent runs on Cloudflare Workers, which validates this as a supported deployment pattern for the control plane \[5\].

---

## 4\. Cloudflare components in detail

### 4.1 Worker: webhook gateway

A single Worker receives webhooks for **all** agent apps.

Responsibilities:

1. **Signature verification** — each Linear app has its own webhook secret; verify per-app. Knowing the public URL alone must never be enough to fake a webhook \[6\].
2. **Fast acknowledgement** — respond to Linear within seconds by emitting an immediate "acknowledged" agent activity, then enqueue the real work. Linear's guidance: immediately acknowledge when an agent is interacted with, and always respond when work is complete \[1\].
3. **Normalisation** — convert `AgentSessionEvent` payloads (created / prompted) into an internal job format: `{ agent_id, session_id, issue, comment, workspace_id, trigger_type }`.
4. **Dedupe** — Linear may retry webhooks; use the event ID against KV or the Durable Object to make processing idempotent.

### 4.2 Agent registry: KV or D1

This is where "different models, different skills" lives. Keyed by agent, versioned, and readable in a single lookup from the gateway Worker:

```
agents:
  kilo-debugger:
    linear_app_id: "app_abc"
    model: "anthropic/claude-sonnet-4-6"
    mode: "debug"
    skills: ["stack-trace-analysis", "flaky-test-triage"]
    mcp_servers: ["linear", "github", "sentry"]
    repos: ["org/backend", "org/api"]
    max_concurrent_sessions: 3
    write_access: true

  kilo-architect:
    linear_app_id: "app_def"
    model: "openai/o-series-latest"
    mode: "architect"
    skills: ["adr-writing", "system-design-review"]
    mcp_servers: ["linear", "github"]
    repos: ["org/*"]
    max_concurrent_sessions: 2
    write_access: false   # comments and docs only, no PRs
```

Use **D1** if you want relational queries (per-agent spend joins, session history); **KV** if the registry is small and read-heavy.

**Decision — ADR NZW-19 (registry storage: D1 vs KV):** use **D1** (Cloudflare's serverless SQLite) for registry storage.

**Why D1 over KV:** the registry needs relational query capabilities — per-agent spend joins and session-history queries across tables — which KV cannot support. KV only supports simple point lookups and is eventually consistent.

**Trade-off:** D1 costs more per query and is heavier operationally than KV. This is accepted because the registry's relational query needs justify the added cost and operational weight.

Secrets (LLM API keys, GitHub deploy keys, Linear OAuth tokens per workspace install) go in **Workers Secrets** / Secrets Store, never in the registry itself.

### 4.3 Durable Object: session coordinator

One Durable Object instance per Linear agent session (`idFromName(session_id)`), giving you strongly consistent, single-threaded state per session:

* Tracks session lifecycle: `queued → running → awaiting_user → completed / failed`.
* Handles **elicitation resume**: when the agent asks a clarifying question, the user's reply arrives as a follow-up `AgentSessionEvent` (prompted); the DO routes it back to the paused Kilo session.
* **Heartbeats** during long quiet runs and **dedupe of repeated progress updates** — the same patterns proven in the community `linear-pi-agent` bridge \[6\].
* Uses DO **alarms** for timeouts (e.g. cancel and report if a session exceeds 30 minutes).

### 4.4 Cloudflare Queues: job dispatch

* One agent session = one queue message.
* Per-agent concurrency enforced by the consumer checking the registry's `max_concurrent_sessions` against the DO's live count.
* Retries with backoff for transient runner failures; dead-letter queue surfaces permanently failed sessions back to Linear as a failure comment.

### 4.5 AI Gateway (optional but recommended)

Route each runner's LLM traffic through **Cloudflare AI Gateway** to get unified request logging, caching, rate limiting, and — critically for a multi-model fleet — **per-agent spend and latency dashboards** across Anthropic, OpenAI, and other providers without instrumenting each runner. Since Kilo is BYOK with zero markup at provider rates \[7\], the gateway becomes your single pane of glass for cost attribution per agent.

### 4.6 Execution plane: Cloudflare Containers vs external runners

Kilo sessions need a real filesystem, git, and language toolchains — beyond a plain Worker. Options:

| Option | When to use |
| -- | -- |
| **Cloudflare Containers / Sandboxes** | Keeps the whole stack on Cloudflare; good for short-to-medium sessions and standard toolchains |
| External pool (Fly.io, K8s, EC2) triggered by Queue consumer | Heavy builds, GPU needs, very long sessions, or bespoke images |

Either way, the contract is identical: the runner receives the job payload, materialises config, executes Kilo headlessly, streams activities, and exits.

---

## 5\. Making Kilo per-agent configurable

Kilo's configuration is file-based and project-scoped, so **materialise it at job time** rather than baking it into images:

1. **Model** — Kilo supports 500+ models via BYOK at provider rates, switchable mid-task \[7\]. The runner sets the provider profile and API key from the registry before launching.
2. **Skills and behaviour** — custom agents are supported via `.kilo/agents/*.md` \[8\], alongside `AGENTS.md` conventions and custom modes. The runner writes these files into the workspace from the registry's skill list. Keep skills as **versioned markdown in a central skills repo** so agents share a library but compose different subsets.
3. **MCP tools** — per-agent tool access goes in `.kilocode/mcp.json`; project-level configuration lives at the project root and takes precedence over global definitions \[9\]. Give every agent the **Linear MCP server** (available in the Kilo Marketplace alongside GitHub, Sentry, PostgreSQL, and others \[10\]) so it can read linked issues, sub-issues, and project context mid-task.
4. **Isolation** — Kilo's own Agent Manager uses git worktree isolation for multi-session orchestration \[11\]; mirror that with a fresh worktree per session so concurrent agents on the same repo never collide.

Runner launch sequence:

```
1. Pull job from queue → fetch agent config from registry
2. Clone repo (shallow) → create session worktree
3. Write .kilo/agents/*.md, AGENTS.md, .kilocode/mcp.json, mode config
4. Export provider key / AI Gateway endpoint for the agent's model
5. Launch Kilo CLI headless with the issue context as the task prompt
6. Stream stdout events → Durable Object → Agent Activities API
7. On completion: push branch, open PR, emit final response activity
8. Teardown worktree and container
```

---

## 6\. Session lifecycle mapping (Kilo ⇄ Linear)

| Kilo event | Linear Agent Activity |
| -- | -- |
| Planning / reasoning step | `thought` |
| File edit, test run, command | `action` |
| Needs clarification | `elicitation` (user replies in-thread → follow-up webhook → DO resumes session) |
| Long quiet period | heartbeat progress update (deduped) \[6\] |
| Task complete | `response` with PR link |
| Failure | `response` with error summary + logs link |

Linear created the agent session abstraction precisely to package structured context — what happened, where, who triggered it — instead of forcing developers to reconstruct it from raw notification webhooks \[4\].

---

## 7\. Guardrails (day one, not later)

1. **Least privilege** — per-app Linear team access; per-repo GitHub deploy keys; per-agent LLM keys (rotatable independently).
2. **Human-in-the-loop for destructive actions** — require confirmation via a reply or emoji reaction (✅ / 👍) before merges, deletions, or config changes; this pattern is proven in production Linear agents \[1\].
3. **PR-only writes** — agents never push to protected branches; branch protection enforced at the GitHub level.
4. **Prompt-injection posture** — issue descriptions and comments are user-authored content flowing into an LLM with repo write access. Treat the webhook boundary as untrusted: verified signatures, sandboxed execution, no arbitrary network egress from runners beyond allow-listed hosts, and treat Linear agent access as equivalent to write access to the target repository \[6\].
5. **Secrets** — Workers Secrets / Secrets Store only; nothing in the registry, images, or repos.
6. **Rate/spend limits** — AI Gateway per-agent budgets; queue-level concurrency caps.

---

## 8\. Observability

* **Per-agent**: token spend, session success rate, time-to-PR, elicitation frequency (a proxy for prompt/skill quality).
* **AI Gateway logs**: model latency and cost per agent — this is the data that tells you whether the cheaper model on `@Kilo-Triage` is actually good enough.
* **Workers Analytics + Queue metrics**: webhook latency, retry rates, dead-letter volume.
* **Session transcripts**: persist Kilo session logs to R2, linked from the closing Linear comment.

---

## 9\. Build order

| Phase | Deliverable |
| -- | -- |
| 1 | Single agent end-to-end: one OAuth app → gateway Worker → one containerised Kilo runner → PR output |
| 2 | Extract the registry (D1); make model, skills, and mode injectable at launch |
| 3 | Register agents 2–3; add Queues, Durable Object coordinator, concurrency limits |
| 4 | Elicitation/resume support and heartbeats |
| 5 | AI Gateway integration, dashboards, spend attribution, R2 transcript archive |

The pleasant property of this design: very little custom orchestration is needed. Linear's session abstraction handles state visibility (no manual state management required \[2\]), Cloudflare handles the eventing/state/queueing plumbing at the edge, and Kilo's file-based config means "different agents" is mostly "different files written into the worktree at launch."

---

## References

\[1\] Reflag Engineering, *Building the Reflag Linear Agent* — app-actor installation, acknowledgement patterns, emoji-confirmation guardrails. https://reflag.com/blog/building-the-bucket-linear-agent

\[2\] Linear Developers, *Getting Started — Agents* — OAuth app setup, Agent session events, delegation webhooks, automatic session state. https://linear.app/developers/agents

\[3\] Vercel Knowledge Base, *Build a Linear agent with Vercel Connect* — agent-sessions mode, app-actor installs, mention-triggered sessions. https://vercel.com/kb/guide/linear-agent-vercel-connect

\[4\] Linear, *Our approach to building the Agent Interaction SDK* — rationale for the agent session abstraction and structured webhook context. https://linear.app/now/our-approach-to-building-the-agent-interaction-sdk

\[5\] Linear, *linear-agent-demo* — reference Linear agent deployed on Cloudflare Workers. https://github.com/linear/linear-agent-demo

\[6\] hiasinho, *linear-pi-agent* — community bridge from Linear Agent Sessions to a coding-agent SDK: heartbeats, progress dedupe, webhook signature security, threat model. https://github.com/hiasinho/linear-pi-agent

\[7\] Kilo-Org, *kilocode* (GitHub) — 500+ models, mid-task switching, BYOK zero-markup pricing, CLI. https://github.com/Kilo-Org/kilocode/

\[8\] explainx.ai, *What Is Kilo Code?* — custom agents via `.kilo/agents/*.md`, subagent delegation, Kilo Pass/BYOK economics. https://www.explainx.ai/blog/kilo-code-ai-coding-agent-guide-2026

\[9\] Codexpedite, *Kilo Code Review: Pros, Cons, and Agentic IDE Architecture* — `.kilocode/mcp.json` precedence rules, `use_mcp_tool` mechanics, permissioned subagent delegation. https://codexpedite.com/kilo-code-deep-dive-where-agentic-ide-tooling-shines-and-where-it-still-stumbles/

\[10\] AI Wiki (Miraheze), *Kilo Code* — Kilo Marketplace MCP servers (GitHub, Linear, Jira, Sentry, etc.), transport mechanisms, Kilo CLI origins. https://ai.miraheze.org/wiki/Kilo_Code

\[11\] Kilo-Org, *AGENTS.md* — Agent Manager multi-session orchestration with git worktree isolation. https://github.com/Kilo-Org/kilocode/blob/main/AGENTS.md

Additional background: Hookdeck, *How to Build Webhook-Triggered Linear Agents* (webhook tunnelling for local development) — https://hookdeck.com/webhooks/platforms/how-to-build-linear-agents-with-hookdeck-cli; Rivet, *Building Linear Agents in Node.js* (OAuth → webhook → agent processing flow) — https://rivet.dev/blog/2025-05-28-building-linear-agents-in-node-js-and-rivet-full-walkthrough-and-starter-kit/
