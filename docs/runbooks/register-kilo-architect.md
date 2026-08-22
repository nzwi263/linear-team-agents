# Runbook: Register the `@Kilo-Architect` Linear OAuth App

**Issue:** NZW-11 — Register @Kilo-Architect Linear app
**Owner:** Linear workspace admin (manual, admin-only action)
**Status:** Draft — pending manual registration

This runbook walks a Linear admin through registering the `@Kilo-Architect`
agent persona as a Linear OAuth application, exactly as required by NZW-11:

1. Create the OAuth app.
2. Enable webhooks and **Agent session events**.
3. Generate the webhook signing secret.
4. Configure workspace/team permissions.

It is derived from:

- `docs/multi-agent-kilo-linear-architecture.md` §2 (one app per agent persona) and §4.2 (registry entry for `kilo-architect`).
- `docs/adr/NZW-10-one-linear-oauth-app-per-agent-persona.md` (the accepted decision this issue implements).

> **Important:** Linear developer-console registration is a manual, admin-only
> action. Nothing in this repo performs it automatically. This runbook and the
> accompanying `registry/kilo-architect.yaml` are the codified artifacts an
> admin follows and records results into.

---

## Prerequisites

- A Linear workspace with **admin** access.
- Access to the workspace's developer settings (Settings → API / OAuth apps).

---

## Step-by-step checklist

Legend: **[MANUAL]** = performed in the Linear console by an admin.
**[REPO]** = references a repo artifact (no console action).

### 1. Create the OAuth application **[MANUAL]**

1. In Linear, open **Settings → API** (or **Settings → Workspace → API**).
2. Under **OAuth applications**, select **Create new application**.
3. Set the application **name** to `Kilo-Architect` (this is the @-mentionable
   identity shown in the workspace).
4. Configure it as a **standard OAuth application** (an app actor — the agent
   acts as the application itself, not as an individual user).
5. Upload an avatar for the `@Kilo-Architect` identity.

> **TODO / needs confirmation:** the exact OAuth **scopes** to request are not
> specified in the repo docs. `docs/multi-agent-kilo-linear-architecture.md`
> only says "configure it as a standard OAuth application" and, in §7, mandates
> least-privilege team access. Confirm the required scopes against Linear's
> Agents docs (https://linear.app/developers/agents) before saving. Expected
> minimum: read/write for issues and comments only — `write_access: false` in
> the registry (no PRs).

### 2. Enable webhooks + Agent session events **[MANUAL]**

1. On the app's settings page, enable **Webhooks**.
2. Under event subscriptions, select **Agent session events**
   (per `docs/multi-agent-kilo-linear-architecture.md` §2 and ADR NZW-10).
   - Agent sessions are created automatically when the agent is @-mentioned or
     delegated an issue; session state updates automatically from emitted
     activities — no manual state management is required.

> **TODO / needs confirmation:** the repo docs do not enumerate which specific
> Agent session event subtypes (e.g. `created`, `prompted`) must be subscribed.
> The gateway normalises `created`/`prompted` payloads
> (`docs/multi-agent-kilo-linear-architecture.md` §4.1), so subscribe to at
> least those. Confirm the full list against Linear's Agents docs.

### 3. Generate the webhook signing secret **[MANUAL]**

1. On the app's webhook settings, generate the **signing secret**.
2. Store it as a **Workers Secret / Secrets Store** entry — never in the repo,
   registry, or images (`docs/multi-agent-kilo-linear-architecture.md` §4.2, §7).

> The signing secret is per-app. The webhook gateway verifies signatures
> per-app, so this secret must be keyed to `@Kilo-Architect` and kept separate
> from other personas' secrets (§4.1).

### 4. Configure workspace/team permissions **[MANUAL]**

1. Install the app into the workspace as an **app actor**.
2. Restrict **team access** to the minimum teams `@Kilo-Architect` needs
   (least privilege — §7 guardrail 1: "per-app Linear team access").
3. Confirm the persona's write posture matches the registry: `write_access:
   false` (comments and docs only, no PRs) — see `registry/kilo-architect.yaml`.

### 5. Record the app ID in the registry **[REPO]**

1. Copy the generated OAuth **application ID** from the Linear console.
2. Update `registry/kilo-architect.yaml` → `linear_app_id` (currently a
   `TODO` placeholder).

---

## Post-registration verification

- [ ] `@Kilo-Architect` is @-mentionable and assignable in the workspace.
- [ ] A test @-mention creates an Agent session.
- [ ] The webhook gateway receives and verifies an `AgentSessionEvent` using the
      new signing secret.
- [ ] `registry/kilo-architect.yaml` has a real `linear_app_id`.

---

## Remaining manual (Linear admin) steps

The following cannot be done from this repo and remain admin actions:

- Creating the OAuth app and enabling webhooks/Agent session events.
- Generating and storing the signing secret.
- Setting workspace/team permissions.

Everything else — the persona's model, mode, skills, MCP servers, repos, and
concurrency/write posture — is already codified in `registry/kilo-architect.yaml`.
