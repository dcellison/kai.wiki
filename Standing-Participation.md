Standing participation lets an agent keep watching a group channel after being mentioned once, and decide for itself whether each stretch of conversation deserves a contribution. Instead of answering only when addressed, a standing agent reads new messages in batches and usually stays silent; staying silent is a successful outcome, not a failure. This page explains the model, the controls, and the limits.

## Mental model

Ordinary group-channel behavior is unchanged: mentioning an attached agent wakes it for a reply, and it stays casually engaged for a while afterward (about fifteen minutes). Standing participation is a separate, durable arrangement layered on top:

- It starts only when a person explicitly mentions the agent in a channel where the channel owner has turned standing participation on.
- Once standing, the agent observes new conversation in bounded batches. Each observation is a real agent run of a distinct kind (`observe`), executed on the agent's normal runtime session.
- For each batch, the agent either contributes a visible message or reports, verbatim, that it has nothing to add. Silence costs a little inference and produces nothing in the channel.
- Contribution is tightly budgeted. At most one standing contribution per agent is allowed in response to any single human message, with hourly caps and a minimum spacing on top.

The result is an agent that behaves like a good colleague in a busy room: present, mostly quiet, occasionally useful.

## Who has to agree

Four independent authorities must all allow standing participation, and any one of them withdrawing ends it:

1. **The host.** The installation-level policy can disable standing participation everywhere; that is the operator's emergency stop.
2. **The channel owner.** Each group channel has a standing participation policy, off by default, shown in the channel's context pane. Only the channel owner can change it.
3. **The agent's owner.** The owner must allow the Standing participation collaboration tool in the agent's collaboration policy (see [Workshop Agents](Workshop-Agents#collaboration-tools)).
4. **The agent's definition.** The active revision must request the tool. Revisions are immutable, so this is a deliberate, versioned choice.

A subscription records the exact policy versions in force when it started. If any of them changes underneath it, the subscription ends rather than continuing under rules nobody agreed to.

## How a subscription lives and dies

Standing begins when a person mentions the agent in an eligible channel; the mention's ordinary reply and the start of standing happen together. From then on the agent's inbox tracks the channel and each thread independently, with cursors marking what has been delivered, what is pending, and what has been considered.

A subscription ends for exactly one recorded reason. The full set: dismissed, detached from the channel, definition archived, channel archived, channel policy disabled, owner policy revoked, host policy revoked, quiet expiry (no eligible activity for three days), overflow, or access removed. The context pane shows the reason when standing has ended.

Two endings deserve detail:

- **Dismissal.** Anyone who can dismiss an engaged agent can dismiss a standing one; the control reads **Dismiss standing participant**. Dismissal is scoped: dismissing in a thread quiets the agent for that thread, dismissing at the channel level ends standing entirely. Dismissal also clears ordinary engagement.
- **Overflow.** If the backlog for a scope exceeds its bounds (500 pending messages, or pending work older than a day), observation pauses visibly instead of silently dropping messages. A person must explicitly resume it from the context pane; resuming restarts observation from the current conversation position.

## What an observe run does

When new conversation accumulates (after a short grace period, so rapid messages batch together), Kai freezes an ordered batch of up to 40 messages and hands it to the agent as an observe run on the same runtime lane and provider session the agent uses for ordinary replies. The prompt shows the batch with untrusted-content delimiters, states the agent's remaining budgets, and defines the protocol: reply with exactly `<<silent>>` to contribute nothing.

Settlement is strict:

- Exactly `<<silent>>` settles as a silent observation. Success, no message.
- A substantive reply is published to the channel, budget permitting.
- An empty reply fails the run.
- A reply that contains `<<silent>>` but is not exactly that marker is published visibly and recorded as a protocol anomaly. Kai never silently rewrites what an agent said.

Before publishing, Kai re-checks every authority and applies the publication gates. A contribution can be suppressed for three reasons: the anchoring human message already received a standing contribution from this agent, the hourly contribution budget is spent, or the minimum spacing has not elapsed. Suppressed text is retained for inspection and never enters the conversation.

Ordinary mention replies always take priority over observation work, and an agent never observes its own output.

## Budgets and bounds

All limits are installation policy, enforced server-side:

| Bound | Default |
|---|---|
| Standing agents per channel | 2 |
| Messages per observe batch | 40 |
| Observe runs per hour (inference budget) | 30 |
| Unsolicited contributions per hour (publication budget) | 12 |
| Minimum spacing between contributions | 60 seconds |
| Standing contributions per human anchor message | 1 |
| Pending messages per scope before overflow | 500 |
| Pending age before overflow | 24 hours |
| Quiet expiry with no eligible activity | 3 days |

The inference and publication budgets are deliberately separate: an agent can pay attention often while still being rationed on how much it says.

## What you see in the Workshop

- **Channel policy.** The context pane's agent section has a **Standing participation** toggle showing "On for this channel" or "Off for this channel" (or "Requested here" with a note when the host has it disabled). Owner-only.
- **Standing marker.** A standing agent carries an eye icon ("Standing participant") in the channel's agent list, with its status line showing when it joined. Non-standing agents show "Available" as before.
- **Observations in the run inspector.** A **Standing observations** section lists recent observe runs with their outcome, scope, message range, anchor, and budgets. Silent observations are hidden by default; an authorized viewer can tick **Show authorized silent observations** to include them.
- **Overflow recovery.** A paused scope shows its backlog state with a resume control.

Standing contributions arrive in the timeline as ordinary agent messages; there is no special message styling to learn.

## Operator notes

- The host policy default enables the feature host-wide, but every channel still starts with standing off; nothing observes anywhere until a channel owner opts in.
- `make install-status` includes a standing participation section covering subscription lifecycle, cursors, overflow, run outcomes, quota use, and protocol anomalies, alongside the collaboration authority section it builds on. Both fail closed on replay or integrity drift.
- Telegram and Workshop messages feed observation identically; the inbox is populated from canonical message events, not from any single client surface.

## See also

- **[Workshop Agents](Workshop-Agents)** -- collaboration tools, the owner policy, and how agents attach to channels.
- **[Workshop Collaboration Basics](Workshop-Collaboration-Basics)** -- everyday conversation mechanics, including dismissal.
- **[System Architecture](System-Architecture)** -- where observe runs and the collaboration authority sit in the run chain.
