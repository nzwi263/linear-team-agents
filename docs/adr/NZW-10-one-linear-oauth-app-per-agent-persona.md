# ADR NZW-10: One Linear OAuth App per Agent Persona

**Status:** Accepted
**Date:** 2026-08-22
**Deciders:** Nzwisisa Chidembo
**Related:** [NZW-10](https://linear.app/nzwisisa/issue/NZW-10/adr-one-linear-oauth-app-per-agent-persona), `docs/multi-agent-kilo-linear-architecture.md` §2

## Context

The architecture proposes a fleet of Kilo Code agents operating as first-class teammates inside Linear, each with a different LLM model, skill set, and MCP tool access. Linear agents are installed as OAuth applications acting as **app actors** — the agent acts as the application itself rather than as an individual user, and appears in the workspace as an @-mentionable teammate.

The open question is how to register these agents in Linear: one shared application with internal routing, or one application per agent persona.

## Decision

Register **one Linear OAuth app per agent persona** (e.g. `@Kilo-Architect`, `@Kilo-Debugger`, `@Kilo-Reviewer`, `@Kilo-Triage`).

Each app gets its own identity, avatar, workspace/team permissions, and webhook signing secret. Users delegate work by assigning an issue or @-mentioning the specific agent.

For each app: create a new Application in Linear, configure it as a standard OAuth application, enable webhooks, and select **Agent session events**. Agent sessions are created automatically when an agent is mentioned or delegated an issue; session state is visible to users and updates automatically from the agent's emitted activities — no manual state management is required.

## Alternatives (rejected)

**Single app with internal routing** (by label or slash command): cheaper to register, but muddies the UX, prevents per-agent permissioning, and collapses the audit trail into one identity.

## Consequences

Positive:

- Each agent has an independent identity, avatar, workspace/team permissions, and audit trail.
- Per-agent permissioning is possible (least-privilege team access per app).
- Per-app webhook signing secrets allow per-agent signature verification.

Negative:

- More applications to register and manage than a single shared app (registration is not the cheapest option).
