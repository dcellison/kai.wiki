Agents are the durable AI participants of the Workshop. This page covers the Agents workspace: creating an agent, how definitions and conversations relate, revisions, collaboration tools, runtime settings, archiving, and how agents behave inside channels, including delegation. For everyday conversation mechanics, see [Workshop Collaboration Basics](Workshop-Collaboration-Basics); for agents that keep watching a channel, see [Standing Participation](Standing-Participation).

## Mental model: shared definition, private conversation

An agent has two halves with very different sharing rules:

- **The definition is shared.** An agent's handle, display name, purpose, instructions, and declared capabilities form one canonical record. Every workshop member can see and enable an active definition, but only the owner can change one; drafts stay visible to their owner alone. Definitions are versioned; each revision is immutable once saved.
- **The conversation is private.** When you enable an agent, you get your own direct lane with it, owned by you. Your conversations with the agent, and everything it remembers about you, belong to you alone. Another person enabling the same definition gets a separate lane and a separate memory; nothing crosses over.

So "the same agent" for two people means the same instructions, not the same experience. Each person's copy runs under an execution profile, accumulates its own memory, and can be archived independently. Group channels work differently: there the whole room shares one agent conversation, covered under Agents in channels below.

## The Agents workspace

Open **Agents** from the sidebar. The header shows how many agents are enabled and how many are active, the live connection state, and a **Create agent** button. Selecting an agent opens its detail view:

- Avatar, display name, @handle, and description.
- A lifecycle badge: **active**, **draft**, or **archived**.
- A button to start or open your conversation with it.
- An ownership note: whether you own this agent or someone else does. Either way, conversations and memory stay private per person.
- The active definition revision with its capability tags, the full revision history, the revision editor, and runtime settings, covered below.

## Creating an agent

**Create agent** opens a guided four-step dialog: **Identity**, **Role**, **Runtime**, **Review**.

- **Identity** collects the handle (the agent's @name: lowercase, a letter followed by letters, digits, or underscores, up to 32 characters, in one namespace shared with people), display name, avatar symbol, and one-line description.
- **Role** collects the purpose (the agent's charter), the instructions that shape every response, declared capabilities, and the collaboration tools the agent may use (both covered below).
- **Runtime** offers only choices you are actually authorized to use: backend, model, workspace, and timeout per authorized runtime profile, with readiness shown per option. If nothing is available, the dialog names the blocker instead of failing later.
- **Review** confirms everything and creates the agent.

Creation runs as one recoverable operation. Kai applies the definition, your enablement, the runtime registration, and the collaboration policy as recorded stages; if the process is interrupted, nothing is half-created. An interrupted setup appears as **Draft** or **Needs attention** with a **Continue setup** button, and continuing resumes exactly where it stopped with your saved choices; it never produces a duplicate agent. A finished agent shows as **Ready** with your direct lane available immediately.

The creator becomes the agent's owner: revising, activating, archiving, and the collaboration policy are owner actions.

## Definition revisions

Definitions are versioned, and revisions are immutable: saving never edits an existing revision, it creates a new one.

- The detail view shows the **active** revision, the one conversations actually use, and the list of all revisions.
- **New revision** opens an editor prefilled from the latest revision: Purpose, Instructions, Declared capabilities, and the requested collaboration tools.
- **Saving a revision does not put it into use.** A saved revision sits in the list until you press **Activate** on it. This is deliberate: you can draft, compare, and roll back by activating any revision, old or new.

If an agent is not behaving the way its newest revision says it should, check which revision is active first.

## Declared capabilities

Each revision declares capabilities from a fixed set:

| Capability | Meaning |
|---|---|
| Text generation | Create ordinary text responses. |
| Tool activity | Expose bounded tool activity in the run inspector. |
| Workspace execution | Work within an already-authorized workspace. |
| Image input | Accept images when the selected runtime supports them. |
| Agent delegation | Delegate bounded tasks to other active agents in a shared channel. |

Capabilities are descriptive, not permissive. Declaring a capability grants nothing; it does not add tools, credentials, or data access. Execution profiles and workspace authorization, which operators control, decide what an agent can actually do. Capability tags exist so people browsing agents know what a definition is built for.

## Collaboration tools

Beyond replying, an agent can act inside its channel through a fixed set of collaboration tools. Unlike declared capabilities, these are real permissions, and three parties must agree before one is usable:

1. The active **revision** requests the tool (an immutable, versioned choice).
2. The **owner** allows it in the agent's collaboration policy.
3. The **host** (installation policy) permits it.

A tool works only when all three align; the policy card shows each tool's Revision, Owner, Host, and "Next attempt" status so you can see exactly why something is or is not available. The tools:

| Tool | What the agent can do |
|---|---|
| Context reading | Read bounded canonical conversation context. |
| Reactions | Add or remove reactions on messages. |
| Progress updates | Publish visible progress messages while working. |
| Thread replies | Reply inside an existing thread mid-run. |
| Artifacts | Publish a bounded file artifact with provenance. |
| Agent delegation | Delegate bounded work to another active agent. |
| Standing participation | Remain available for bounded observation in opted-in group channels (see [Standing Participation](Standing-Participation)). |

Every tool use is bounded per run attempt with server-owned quotas (shown on the policy card), authorized at the moment of use, and recorded: the run inspector shows each action with its outcome, and denials appear there rather than vanishing. Context reads return conversation content explicitly marked as untrusted data. Agent reactions never wake other agents, and agent-published messages never trigger mention notifications or further agent wakeups on their own.

The **Collaboration tools** card in the agent detail view is where the owner manages this. Policy changes apply to newly accepted run attempts; a run already in flight keeps the snapshot it started with unless the owner presses **Revoke active access**, which cuts off every live grant immediately. Non-owners see a read-only view of revision requests and resulting availability.

For agents created before collaboration tools existed, a definition that declared the old Agent delegation capability keeps exactly that one tool allowed; nothing newer is ever enabled silently.

## Enabling an agent

A definition on its own does nothing. To talk to an agent, you enable it, which activates the shared definition into your own private direct lane:

1. Open the agent in the Agents workspace and choose **Enable agent** on an execution profile. The profile determines the backend and execution identity the agent runs under; an advanced disclosure lets you pick a specific profile when more than one is available.
2. A direct message channel with the agent appears in your sidebar. It is owned by you and invisible to everyone else.
Group channels are separate: an agent joins a group channel when the channel owner attaches it (see Agents in channels below); your personal enablement plays no part there.

Enablement is per person. Disabling or archiving your lane does not affect anyone else's use of the same definition.

## Runtime settings

The agent detail view includes inline runtime settings for your lane: backend, model, and response timeout, each with Apply and Reset to policy. Defaults come from the operator's runtime policy; you only need to touch these to override them, and Reset to policy returns to the operator-managed default. Workspace settings (active workspace and per-workspace overrides) live alongside them.

The same settings are reachable from the Settings view; links that point at an agent's settings land in the Agents workspace runtime section.

## Agents in channels

In group channels, agents are **attached** by the channel owner and **sponsored** by a person. The sponsor is the member whose enabled runtime authorizes the agent in that channel; the context pane's Agent attention section names the sponsor for each attached agent.

Within one group channel, everyone talks to the same agent conversation: the agent runs one shared backend session per channel, so it keeps a single coherent memory of the room's discussion no matter who addresses it, while every action it takes is still attributed to the exact person whose message triggered it. Personal, principal-owned abilities (a person's memory, jobs, files) are never reachable from that shared session; they stay bound to private direct lanes.

Each attached agent shows an attention state:

| State | Meaning |
|---|---|
| Available · not standing | Attached and ready; not currently participating. Mention it to engage it. |
| Awake in this channel | Engaged; it is following the conversation and may respond without a fresh mention for a short while. |
| Standing participant (eye icon) | Observing the channel continuously under [Standing Participation](Standing-Participation). |
| Standing ended (with reason) | A standing subscription ended; the reason is shown. |
| Unavailable until its sponsor re-enables this runtime | The sponsor's runtime for this agent is disabled, so the agent cannot run here until the sponsor re-enables it. |

**Dismiss** puts an engaged agent back to sleep without removing it from the channel; it stays attached and can be mentioned awake again. Dismissing also ends a standing subscription. Detaching an agent entirely is a channel-management action for the owner (**Manage channel agents**).

### Delegation

An agent whose Agent delegation tool is effective can hand bounded sub-tasks to other active agents in the same group channel. Delegation is fully visible: each delegated task is a real message in the channel, and the result links back to it; nothing happens off-conversation. The server owns the limits and callers cannot override them: at most 3 levels deep, 3 distinct targets per run, 4 exchanges per agent pair, 12 delegated runs in total per originating run, and a 10 minute overall budget, with cycles (an agent delegating back into its own chain) rejected outright. Direct messages never delegate; the tool exists only in shared group channels.

## Archiving

**Archive definition** retires an agent. Archived agents keep their history: your direct lane with an archived agent becomes read-only rather than disappearing, and the definition remains in the archive dialog for review or restore. Archiving is an owner action, and like revisions it is reversible.

## Good to know

- **Declared capabilities grant nothing; collaboration tools do.** Capabilities describe intent. Tools are permissions, and each needs the revision, the owner, and the host to agree.
- **Direct conversations and memory are private per person**, even when the definition is shared. Group channels are the exception by design: there, one shared agent conversation serves the whole room.
- **A revision must be activated after saving.** Until you press Activate, conversations continue on the previously active revision.
- **Interrupted creation is safe.** Continue setup resumes with your saved choices and never duplicates an agent.

## See also

- **[Workshop Collaboration Basics](Workshop-Collaboration-Basics)** -- channels, threads, mentions, runs, and the composer.
- **[Standing Participation](Standing-Participation)** -- agents that keep watching a channel and choose when to speak.
- **[Multiple Backends](Multiple-Backends)** -- the backends an execution profile can run an agent on.
- **[Memory](Memory)** -- how agent memory works under the hood.
