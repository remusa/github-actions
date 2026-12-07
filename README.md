# github-actions

Shared reusable GitHub Actions workflows for remusa forks.

## Workflows

### `sync-upstream.yml` — fork upstream auto-sync

Merges an upstream repo's branch into the calling fork daily (plus manual
`workflow_dispatch`). Noop when up to date; direct push on a clean merge;
`upstream-sync` branch + PR when the merge conflicts. See the header comment
in the workflow file for the caller snippet.

Callers pin **`@v1`** (moving major tag). Rationale over the alternatives:

- `@main`: zero toil, but every commit to this repo runs unattended at
  05:00 UTC across all forks. One bad scriptlet breaks every fork's sync
  until someone notices.
- SHA pin: immutable, but every fix means bumping N callers.
- `@v1`: one deliberate release step (test, tag, move `v1`), near-zero
  caller toil, and any caller can hold back on `v1.0.0` if needed.

## Releasing

1. Change on a branch, push, and point **one** fork's caller at the branch
   ref temporarily (`uses: .../sync-upstream.yml@<branch>`).
2. `gh workflow run sync-upstream.yml --repo remusa/<pilot-fork>` and
   confirm green.
3. Point the pilot back at `@v1`, merge here, then tag:
   `git tag -a v1.X.Y -m ... && git push origin v1.X.Y && git tag -f v1 && git push -f origin v1`.

## Callers

| Fork | Upstream |
|---|---|
| `remusa/bookorbit-android` | `deranjer/bookorbit-android` |
| `remusa/CrossInk-Bookorbit` | `agosez/CrossInk-Bookorbit` |
| `remusa/nebulos` | `afbrh/nebulos` |
| `remusa/netbird` | `netbirdio/netbird` |
| `remusa/opgginc-homebrew-tap` | `opgginc/homebrew-tap` |
| `remusa/pythonscad` | `pythonscad/pythonscad` |
| `remusa/windisplay` | `zpix1/windisplay` |
| `remusa/zmk-config-totem` | `GEIGEIGEIST/zmk-config-totem` |

(`remusa/opencode-bar` excluded: archived, schedules never run there.)

## Gotchas (learned 2026-11-25, still true)

- Workflow files must be added via **git push over SSH**, not the contents
  API — the OAuth token lacks `workflow` scope.
- The caller's `permissions:` block (`contents: write`, `pull-requests: write`)
  is what elevates `GITHUB_TOKEN`; it cannot live in the reusable workflow.
  There is deliberately no `workflows` permission: GitHub's workflow parser
  rejects that key, and an App token cannot push workflow-file changes anyway.
  A clean merge that touches a workflow file falls back to the `upstream-sync`
  PR path — merge it in the UI.
- `on: schedule` must live in the caller: a schedule in the shared repo
  would run in the shared repo's context, not the fork's.

## Why PR creation lives in the caller (learned 2026-12-07)

`gh pr create` with `GITHUB_TOKEN` works in a caller workflow but is refused
(`Resource not accessible by integration`) inside the cross-repo reusable
workflow — proven by direct A/B on remusa/windisplay. So the reusable job
only merges + pushes (both fine on the token or PAT) and reports
`result`/`reason` outputs; each caller has a small `notify` job that opens
the PR. See the caller example in the workflow header. The repo also needs
Settings > Actions > allow GitHub Actions to create and approve pull
requests (`can_approve_pull_request_reviews`, API-settable, now true on
all forks) — without it even the caller-side create is refused.

## Full automation: `UPSTREAM_SYNC_PAT` (optional)

Out of the box the bot pushes with `GITHUB_TOKEN`, which GitHub refuses
whenever a merge touches `.github/workflows/*` (App tokens can't update
workflow files, and `workflows: write` is not a valid token permission —
the parser 422s it). Those runs fail red with manual-merge instructions.

For unattended sync of those too, add a PAT to each fork
(Settings > Secrets and variables > Actions > New repository secret):

- Name: `UPSTREAM_SYNC_PAT`
- Scope: `workflow` (covers the push; classic PAT, longest expiry you
  tolerate — note the rotation date somewhere you will see it)

No caller change needed (`secrets: inherit` already passes it through).
Without the secret everything else works exactly as before.
