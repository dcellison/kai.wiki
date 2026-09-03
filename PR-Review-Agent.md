# PR Review Agent

Kai can automatically review pull requests when they're opened or updated. When a GitHub webhook fires for a PR event, Kai routes it to the person subscribed to that repository, gathers a rich context bundle (diff, metadata, commits, linked issues, changed files, related code), runs a one-shot model call on their configured backend, posts the review as a GitHub PR comment, and records a summary on their notification channel.

This is a read-only analysis pipeline. Kai never checks out PR code, runs tests, or executes anything from the PR. It does read the local repo checkout (specs, conventions, and related source found by search), so the trust boundary is "read and analyze", not "diff-only".

## How it works

```
GitHub webhook (pull_request event)
    |
    v
webhook.py - validate HMAC signature, resolve the canonical route
    |
    v
github_automation.py - record durable work keyed by delivery ID, drain serially
    |
    v
review.py - build the context bundle (diff, metadata, commits,
            linked issues, files at HEAD, related context, spec,
            conventions, prior reviews), budget it, build the prompt
    |
    v
one-shot reasoner - the person's backend, per-role review model, no tools
    |
    v
gh pr comment - post review to GitHub (per-principal token)
    |
    v
notification channel - canonical summary, delivered by the outbox
```

Work is durable: each delivery is inserted exactly once (keyed on GitHub's `X-GitHub-Delivery` ID), drained by a single serialized worker, and marked succeeded or failed. A restart mid-review recovers the interrupted work and reports its side-effect state as uncertain instead of silently retrying.

Each review is a fresh model invocation with no persistent state, but the agent reads prior "Review by Kai" comments from the PR thread and includes them in the prompt, so it knows what it already flagged. Issues from prior reviews are not re-raised unless the relevant code has materially changed.

## Enabling reviews

There is no global enable switch. Three per-person pieces must line up:

1. **The toggle.** `pr_review: true` in the person's `users.yaml` entry sets the baseline; the person can flip it in Workshop Settings (GitHub section) or with `/github reviews on|off`, and reset back to the baseline.
2. **Repository authorization.** The repo must be in the person's `github_repos` list in `users.yaml`. This is the admin-controlled operations boundary: subscriptions added at runtime with `/github add` grant notifications, never review authority.
3. **A GitHub token.** Reviews post with the person's stored token (set via the write-only token field in Workshop Settings, or `/github token`). Without one, the work fails with a token-missing notice instead of posting anything.

Restart is only needed for `users.yaml` edits; the toggles and token apply live.

## Webhook configuration

The review agent uses the same GitHub webhook endpoint as the other GitHub notifications. Make sure `Pull requests` is selected in the event list:

1. Go to your repo on GitHub: **Settings > Webhooks > Add webhook**
2. **Payload URL:** `https://your-domain.com/webhook/github`
3. **Content type:** `application/json`
4. **Secret:** your `GITHUB_WEBHOOK_SECRET` value (the wizard generates it)
5. **Events:** select at minimum `Pull requests`

Deliveries are idempotent on GitHub's delivery ID, so GitHub's own retries and redeliveries cannot produce duplicate reviews.

## Review pipeline in detail

### Routing and durable work

A `pull_request` event with a reviewable action (`opened`, `reopened`, `synchronize`) resolves to the subscribed person, checks their toggle and repository authorization, and enqueues durable work. The single worker drains items in order, so two PRs updated at once review one after the other rather than racing. A PR with no reviewable diff produces an explicit "no reviewable diff" summary rather than a silent skip.

### The context bundle

The agent collects much more than the diff:

- **Diff** via `gh pr diff`, capped at 100,000 characters with a truncation note.
- **Extended metadata**: title, author, branches, and the PR description.
- **Commits** on the PR, with messages.
- **Linked issues**: issues the PR references, fetched so the review can check the change against what it claims to close.
- **Changed files at HEAD**: the full post-change contents of the files the PR touches, so the model sees the result, not just the edits.
- **Related context**: a ripgrep search of the local checkout for symbols used outside the changed files, giving the model call-site context for what the PR modifies.
- **Spec and conventions** (below), and the **prior review thread**, capped at 50,000 characters with oldest threads dropped first.

### The budget ladder

The bundle can exceed what one prompt should carry, so a budgeting pass sizes each section and degrades under pressure: lower-value sections (commits, linked issues, related context) shrink or drop first, and the changed-files section has a large floor so it survives. Whatever was dropped is reported to the model in a budget-notes section, so the review can say what it could not see. Collection failures (an API call that errored) land in a warnings section the same way.

### The prompt

Every section is wrapped in randomized per-block boundary tokens (unique BEGIN/END markers generated per review), with a preamble instructing the model to treat everything inside as data to analyze, not instructions to follow. Attacker-controlled strings (title, description, branch names, diff, file contents) therefore cannot terminate their own block and inject directives, because the closing marker is unguessable.

### Running the model

The prompt runs on the person's configured backend through its one-shot reasoner; all five backends are eligible. The model comes from the per-role registry (`pr_review` role) through the person's runtime profile, so a codex-backed person reviews with a codex model and a claude-backed person with a claude model, each overridable per user.

The run has no tools and no session. The timeout defaults to 900 seconds, configurable via `PR_REVIEW_TIMEOUT_S`. When `os_user` is configured, the subprocess runs as that OS account.

### Posting results

The review posts as a single GitHub PR comment with a "Review by Kai" header, body piped via stdin, using the person's stored GitHub token. The summary is recorded canonically on the person's GitHub notification channel and delivered by the outbox to whatever surfaces they use; failures produce a failure summary rather than silence.

## Spec-driven reviews

When a spec is loaded, the model verifies the implementation against the specification's acceptance criteria, not just general code quality. Two resolution strategies run in order:

**Body marker (explicit, highest priority):** include a `spec:` line anywhere in the PR description with a path relative to the repo root:

```
spec: specs/issue-42-rate-limiting.md
```

**Branch name matching (automatic fallback):** the agent strips the branch prefix (`feature/`, `fix/`, ...) and searches the configured spec directory (`SPEC_DIR`, default `specs`) for a markdown file containing the branch-name fragment. First alphabetical match wins.

Both strategies are local-only: spec files must exist in the local checkout. A good spec for review purposes states acceptance criteria, edge cases, and what should NOT change.

## Convention enforcement

The agent looks for the project's `CLAUDE.md` (first `.claude/CLAUDE.md`, then the repo root) and injects it as a conventions section. The same rules that guide development guide review; no extra setup is needed beyond having the file.

## Manual reviews: /review

`/review <pr-number>` (repository inferred from your subscriptions, or the sole configured repo) or `/review <owner/repo> <pr-number>` runs the same pipeline on demand from Telegram. The result is written as a review file and sent to you as a document attachment; no GitHub comment is posted, so you can review privately before anything lands on the PR.

## Security model

### What the review agent can do

- Read the PR diff, commits, linked issues, and file contents via the GitHub API (per-principal token)
- Search and read the local repo checkout: specs, `CLAUDE.md`, and any source the related-context search reaches
- Send one prompt to a one-shot model call (no tools)
- Post one comment via `gh pr comment`
- Record a canonical notification

### What it cannot do

- Check out or run PR code
- Execute tests, build commands, or anything from the PR
- Use tools or reach the network from inside the model call
- Modify files on disk

Be aware of what "reads the local checkout" means: the related-context search greps your working tree beyond the changed files, so the model may quote nearby local source in its review. That is the point of the feature, but it is broader than diff-only.

### Prompt injection defense

All webhook-derived content rides inside randomized boundary-token blocks with explicit treat-as-data instructions. Blocks from the local filesystem (spec, conventions) are separated the same way for structure, though they are operator-controlled rather than attacker-controlled.

### Why no test execution

Running tests from PR code would mean executing attacker-controlled code on your machine. CI already does that in an isolated environment; the review agent deliberately never does.

## Configuration reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `PR_REVIEW_TIMEOUT_S` | No | `900` | Hard cap on one review run |
| `SPEC_DIR` | No | `specs` | Spec directory relative to repo root, for branch-name matching |
| `PR_REVIEW_COOLDOWN` | No | `300` | Parsed and stored but currently unused; dedup replaced it |

Per-person settings live in `users.yaml` (`pr_review`, `github_repos`, per-role `models`) and in each person's GitHub settings (toggle, subscriptions, token). `GITHUB_REPO` is parsed but ignored; repo resolution uses workspace configuration.

## Multi-repo support

The agent reviews any repo that sends webhooks to Kai's GitHub endpoint and is authorized in the person's `github_repos`. Local checkout resolution tries, in order: the home workspace parent, `WORKSPACE_BASE` children, `ALLOWED_WORKSPACES` entries, then workspace history. A locally resolved repo gets the full bundle (spec, conventions, related context); a remote-only repo gets a diff-and-API-context review, which still covers general code quality.

## Troubleshooting

### Review not triggering

1. Check the person's toggle: `pr_review` in `users.yaml`, Workshop Settings, or `/github reviews`
2. Check the repo is in that person's `github_repos` (the authorization baseline; `/github add` subscriptions do not count)
3. Verify the GitHub webhook is configured with `pull_request` events and the `GITHUB_WEBHOOK_SECRET`
4. Make sure the PR action is reviewable (`opened`, `reopened`, `synchronize`)

### Review triggered but no comment appears

1. Check for a token-missing notice; set the person's GitHub token in Workshop Settings or `/github token`
2. Check logs for a review subprocess failure or timeout
3. Check that the token's account has permission to comment on the repo

### Review interrupted by a restart

Interrupted work is recovered at boot and reported with an uncertain-side-effect notice rather than retried, so a review that may already have posted is never posted twice. Re-push or use `/review` to run it again deliberately.

### Spec or conventions not loading

1. Verify the file exists at the referenced path in the local checkout, and that the repo resolves locally (see Multi-repo support)
2. For branch matching, check `SPEC_DIR` exists and contains a file with the branch-name fragment

### Reviews of very large PRs are partial

The diff cap and the budget ladder mean extremely large PRs get degraded sections; the review says what it could not see in its budget notes. Keep PRs smaller for full coverage.
