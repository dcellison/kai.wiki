This page explains how Kai's components fit together: the canonical collaboration core, the surfaces that feed it, and the runtimes that do the work. It describes the current architecture; the layer it covers changes fastest, so where this page and the code disagree, trust the code.

## Overview

Kai is a collaboration system for people and agents. At the center is a canonical core: one SQLite database (`kai.db`) holding an append-only event store, with every feature (channels, messages, runs, memory, delivery) derived from it. Around the core sit client surfaces and adapters:

```
People (browser)          People (Telegram app)      GitHub / integrations
      |                          |                          |
      v                          v                          v
Workshop client API        Telegram adapter           webhook ingress
      \                          |                          /
       \                         v                         /
        +------------- canonical core (kai.db) -----------+
        |   event store -> projections -> authorities     |
        |   principals, channels, runs, delivery outbox   |
        +------------------------+-------------------------+
                                 |
                                 v
                   runtime pool (one lane per channel agent)
                   Claude Code and other backends, stream-json
```

The Workshop browser client is the native surface. Telegram is one optional adapter among others. `KAI_ENABLED_ADAPTERS` decides which surfaces an install serves (see the [Workshop Operator Guide](Workshop-Operator-Guide#client-modes)).

The server code lives in `src/kai/workshop/` (roughly ninety modules). Module docstrings are deliberately thorough; they are the reference of record for any subsystem this page summarizes.

## Event store and projections

`store.py` implements the substrate: an append-only event log with deterministic replay. Events are the source of truth; everything else is derived.

- **`event_log`** holds every event ever accepted. Nothing updates or deletes rows.
- **Projections** fold events into query-friendly tables (channels, messages, memberships, agents). `projection.py` is the single canonical collaboration projection, and `projection_checkpoints` records how far each projection has folded, so a projection can rebuild from the log at any time.
- **`schema.py`** is the migration authority, and migrations are additive only: new tables and columns arrive, existing ones never mutate destructively.
- **`authorization.py`** is the one place that answers membership questions; every read and command path consults it rather than re-deriving access rules.

The practical consequence: derived state is disposable. If a projection is wrong or a new feature needs a new shape, the log replays into it. Backup means backing up `kai.db` (plus the artifact files on disk).

## Principals and transport linking

People and agents are both **principals**, canonical rows independent of any messaging platform. A person exists once, with one @handle in a namespace shared with agents.

Transport identities attach to principals instead of defining them. `transport_linking.py` binds an optional external identity (a Telegram user ID) to an existing canonical human; enabling Telegram for a Workshop-provisioned person links to the same principal, keeping their channels and history. `users.yaml` configures the Telegram transport only and is optional when Telegram is disabled.

Agents are durable participants with versioned, immutable definitions, per-person enablement, and single-owner authority. `agent_provisioning.py` creates a ready agent as one replay-safe operation with per-stage receipts (`agent_creation_options.py` reports readiness and authorized runtime choices beforehand, side-effect free), so interrupted setup resumes instead of duplicating. Operator provisioning of humans (`human_provisioning.py`) creates canonical identity and membership only; channels and runtimes attach through their own authorities. `agent_delegation.py` adds bounded agent-to-agent delegation with server-owned hard limits and visible, recoverable delegation trees. The user-facing model is on [Workshop Agents](Workshop-Agents).

## The run execution chain

A message that should make an agent act travels a layered chain, each layer a module with one job:

1. `inbound.py` records the authenticated command as a shadow record.
2. `conversation_commands.py` accepts it atomically and durably acknowledges it before any execution starts.
3. `conversation_runs.py` prepares a run against a protected runtime profile.
4. `routing_policy.py` makes one immutable routing decision per run.
5. `run_execution_authority.py` issues a fenced execution grant.
6. `execution_coordinator.py` owns the lane from accepted run to terminal settlement.
7. `protected_execution.py` (or `private_text_execution.py`) does the work.
8. `terminal_transactions.py` settles the run atomically.
9. `outbound.py` records the assistant result and creates delivery requests in the same transaction.

The fencing in step 5 is what makes restarts and duplicates safe: a grant carries an epoch, and a stale executor (say, a process that lost a race after a crash) fails its fence check instead of double-running or double-delivering.

Around the chain: `wake_policy.py` decides when an agent responds without being addressed (derived from channel kind and engagement), `routing_eligibility.py` explains why a run can or cannot happen somewhere without invoking anything, `run_previews.py` streams ephemeral in-process previews (never durable), `run_traces.py` keeps the durable per-run tool traces the run inspector shows, and `post_run_effects.py` ingests semantic memory after a successful run.

## Collaboration authority

`collaboration_authority.py` is the seam through which a running agent acts on its channel beyond composing a reply: bounded context reads, reactions, progress messages, thread replies, artifact publication, delegation, and standing participation. Two credentials with different jobs make it safe:

- The **persistent runtime credential** proves which backend process is calling. It authorizes nothing stateful on its own.
- A **transient invocation proof** is injected into exactly one backend turn and fenced to that attempt. Only its fingerprint is ever persisted, and it dies on settlement, restart, cancellation, expiry, or any authority change.

At attempt acceptance the authority freezes a grant snapshot: agent revision, owner policy version, host policy version, channel scope, and per-operation quotas. What an agent may do is the intersection of what its immutable revision requested, what its owner allows, and what host policy permits; `collaboration_policy.py` owns the owner side, including emergency revocation of live grants. Every mutation is idempotent, receipted, re-authorized against live state before commit, and visible in run traces. `agent_delegation.py` (bounded, visible agent-to-agent delegation with server-owned depth, fan-out, and elapsed budgets) authorizes through the same seam.

## Standing participation

`standing_participation.py` and `standing_observation.py` implement agents that keep watching a group channel after one explicit mention (the user-facing model is on [Standing Participation](Standing-Participation)). Runs now have two kinds, `respond` and `observe`. The observation inbox is fed from canonical message events, so every producer (Workshop, Telegram, agent publications) feeds it identically; per-scope cursors track delivered, pending, and considered positions. An observe run freezes an immutable message batch at acceptance, executes on the agent's ordinary runtime lane and provider session under a fresh collaboration grant, and settles as silent, published, failed, or protocol anomaly. Publication is gated after the run as well as before it: one standing contribution per human anchor message, independent hourly inference and publication budgets, and a minimum spacing, with suppressed output retained for inspection rather than delivered. Backlog overflow pauses observation visibly and requires a human resume; recovery after restart repairs cursors from the canonical log.

## Runtimes and workspaces

Agents execute as subprocesses of backend CLIs (Claude Code and several others), speaking stream-json rather than running interactively. The pool keys one lane per (channel, agent, runtime profile); the requesting human is deliberately not part of the key, so everyone in a group channel shares one backend conversation while each turn still carries the exact requesting identity. A shared group lane's credential is principal-free and gets only collaboration-invoke scope: principal-owned surfaces (memory, jobs, messages, files) fail closed there and remain reachable only through the per-attempt collaboration proof, which does carry the true requester. Private direct lanes keep full principal-bound scopes. Archiving an agent detaches it from every group channel and retires its runtime lanes in the same transaction.

`runtime_profiles.py` holds protected operator policy: an opaque profile ID maps to an execution identity and authorized backends, so channels reference profiles, never raw credentials or OS accounts. `runtime_pool.py` is the profile-addressed facade over the subprocess pool; `runtime_assignments.py` binds channel agents to profiles; `runtime_sessions.py` preserves conversation continuity per lane. `settings_workspaces.py` is the transport-neutral authority for active workspaces and per-channel-agent execution settings, including conflict and busy semantics.

Model choice is backed by `model_catalogue.py`, a durable catalogue fed by per-backend discovery adapters under a strictly metadata-only contract (a discovery adapter may list models, never generate).

## Delivery: the outbox

Delivery is transport-neutral and durable. Nothing sends a message to a platform directly from a run; the run records intent, and the outbox delivers it.

1. `delivery_planning.py` turns results into transport-neutral delivery intents.
2. `delivery_outbox.py` stores them durably and hands them out with lease-based, at-least-once claims. Purposes are typed: conversation reply, notification, qualification.
3. `delivery_fragments.py` tracks per-fragment send and edit progress (a long reply is many fragments).
4. `delivery_authority.py` maintains authority epochs that fence out stale deliverers, the delivery-side twin of run fencing.
5. `delivery_policy.py` owns eligibility for optional adapters.

**Telegram is one adapter of this pipeline**, not the pipeline. `telegram_delivery.py` and its runtime claim outbox work and translate it into Telegram sends and edits, including artifact uploads and streaming-preview finalization (`streaming_preview.py` keeps the durable preview bindings). The Workshop client needs no adapter at all: it reads canonical state and receives events over SSE. Agent-initiated messages enter through `proactive_publication.py`, recorded canonically before any adapter touches them.

If Telegram is down, outbox work waits and retries under lease; the canonical conversation is already recorded either way.

## Transcript authority

The canonical message projection is the conversation of record. `transcript_export.py` derives recoverable per-channel transcript exports from it, validated against `workshop_transcript_authority`, and the CLI (`python -m kai workshop transcript export`) emits NDJSON. Diagnostics classify retained legacy JSONL history files as non-canonical; they are inputs to history, not authorities over it.

## Migration receipts

Structural change follows one pattern: a one-way, idempotent cutover that writes a durable receipt, with a diagnostic that reports its state. Runtime key cutover (transport-shaped keys to canonical profile keys), memory ownership (`memory_authority.py`), execution and operational state, and thread-unread authority all use it. The receipts make upgrades restartable and observable: `make install-status` shows every cutover's state, and re-running a completed cutover is a no-op.

## Client API and event streams

`client_api.py` serves roughly ninety routes under `/v1/`, registered in four groups (enrollment, read, command, shell). The contract has a few load-bearing properties:

- **Commands acknowledge before executing.** `POST /v1/channels/{id}/commands` returns a durable acknowledgement first; the run happens off the HTTP request's lifetime and results arrive over SSE. A dropped connection never loses an accepted command.
- **Five SSE stream endpoints** (channel timeline, principal, unread, notification, agent events), all position-cursored. A client resumes with `after_position`; when a cursor cannot resume, the server answers HTTP 409 `resynchronization_required` and the client refetches. Streams carry heartbeats and periodic auth rechecks.
- **Capacity bounds.** The server caps streams per principal and per process, answering 429 plus Retry-After beyond the caps (numbers in the [Workshop Operator Guide](Workshop-Operator-Guide#network-exposure)).
- **Two-stage bearer auth.** A short-lived enrollment grant redeems into a long-lived hashed session token; there is no TOTP in the Workshop path (the [TOTP page](TOTP-Authentication) covers a different, Telegram-side gate).
- **A strict shell.** The prebuilt client bundle is served with a restrictive CSP (`default-src 'none'`), no-store caching, and frame denial.

## Process topology

One Python process runs everything on a single asyncio event loop. `application_host.py` constructs the service graph (`KaiCoreServices`, on the order of thirty typed dependencies) and a readiness surface covering the runtime, executor, client API, store, scheduler, GitHub automation, post-run effects, and delegation. `http_adapter.py` owns the HTTP lifecycle: a loopback listener always, plus the optional LAN listener that re-registers only the client API routes. Webhook ingress (GitHub and generic), internal APIs, and Telegram ingress stay loopback only. `scheduler.py` owns schedule timing and routes every firing through the same canonical services as interactive commands.

The process runs as a LaunchDaemon on macOS or a systemd service on Linux, installed and updated by `install.py`; see [Protected Installation](Protected-Installation).

## Isolation

Isolation stacks in layers:

- **OS accounts.** A protected install runs the daemon as a service account, and each persistent agent can run under its own OS account (`user_isolation.py` validates the arrangement). Secrets in `/etc/kai/` stay readable only where needed.
- **Per-principal boundaries.** `authorization.py` gates every channel read and command; `storage_namespaces.py` and `runtime_profiles.py` keep each principal's runtime state apart; memory reads and writes are principal-scoped through `memory_queries.py`.
- **Artifacts.** `artifacts.py` enforces a storage-root boundary, a hard size limit, and per-principal access checks on every download.
- **Untrusted content.** Kai wraps webhook payload text (PR bodies, issue titles) in explicit untrusted-content delimiters before any agent prompt sees it.

## See also

- **[Workshop Operator Guide](Workshop-Operator-Guide)** -- modes, access lifecycle, exposure, CLI, diagnostics.
- **[Workshop Collaboration Basics](Workshop-Collaboration-Basics)** -- the user-facing model of channels, threads, and runs.
- **[Memory](Memory)** -- the memory subsystem in depth.
- **[Multi-User Setup](Multi-User-Setup)** and **[Protected Installation](Protected-Installation)** -- provisioning and OS-level isolation.
