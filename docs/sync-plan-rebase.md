# Sync with upstream: rebase the fork's commits, no merge

Status: plan, not executed. `main` is 20,604 commits behind upstream
(`horizon-rust/horizon`). The fork's own commits are 11 (offline readiness: local 26.3 install,
`play_press`, packaging, release tags, sync tooling).

## Why rebase, not merge

The sync branches from 16 and 23 November only carry a report (`docs/sync-reports/`), because
the upstream moved the launcher core. A merge would drag that whole history in and make the
diff unreadable; a rebase keeps the fork's 11 commits as-is on top of upstream, so a conflict
can only be in the files the fork touched, not in 20k commits.

## Where the fork's commits sit upstream today

- `launcher/src/backend.rs`: the session/play helpers were split. Upstream's `client_as` lives in
  `launcher/src/backend/developer_play.rs`, with an explicit `session_for_game_as` and its own
  policy for dev builds. The fork still has `game_session()` and `play_press()` in `backend.rs`.
  Do **not** pick one side: port the offline rules into the new modules and keep the
  authenticated flow and dev-build policy intact.
- Packaging (`packaging/offline`, `packaging/aerynos`) and the release workflow were untouched
  by upstream at the last check — re-verify before touching them.

## Steps (per weekly run)

1. `git fetch upstream main`; branch `sync/upstream-<date>` from `upstream/main`.
2. `git rebase --onto upstream/main <fork-base> ci-probe/sync/<date>` on the fork's 11 commits.
3. Resolve the launcher session/play ports: `game_session()` → the fallback that lets a local
   26.3 install play without an account; `play_press(prepared, owner, local, busy)` → the
   upstream play state machine, same four-way outcome, still `PrepareThenPlay` for an owner and
   for a local install, still disabled without either.
4. Verify: root-workspace `cargo test` for the launcher + crates the branch changes
   (`tools/check_changed.py`), then `offline-release.yml` by hand with `publish=false`.
5. Push the branch, open a **draft** PR to `main` with this doc attached. No merge by agents:
   the merge (or the decision to wait) is Guilherme's. Force-push only the sync branch.

## Guardrails

- `main` only receives merges from a human, in batches of 5 or after 6 hours.
- The offline packaging (stone, AppImage, deb) stays with the fork; upstream's launcher CI must
  stay green on the sync branch before any merge.
- If the port needs more than one day of work, the sync pauses: a report, not a half port.
