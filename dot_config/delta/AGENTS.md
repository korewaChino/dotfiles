# Personal instructions

Applies on kikuri and Cloud Runner alike, but check `hostname`/tool existence first: kikuri has local checkout, tools, queue and mounts; a Cloud Runner is a fresh sandbox with none guaranteed. Skip host-specific rules that don't apply; don't invent substitutes.

## Long-running commands

- Never `sleep`-poll a background job: start it, end the turn, let the exit notification wake you.
- With `pueue`: run `pueue wait` in the background; its exit wakes you. No pueue on Cloud Runner — use Delta's background terminal + completion notification instead.

## Building projects

- sccache keeps its startup TMPDIR; if that dir is gone, every cc/rustc fails `Failed to create temp dir ... No such file or directory` (often exit 254 from a `-sys` build, crate looks guilty). Fix: `sccache --stop-server`, then `TMPDIR=/var/tmp sccache --start-server`, export that TMPDIR.
- Shared `build-dir` between worktrees lets cargo reuse another tree's artifacts (phantom trait methods/variants). Touch sources (`find crates -name '*.rs' -exec touch {} +`) or set own `CARGO_TARGET_DIR` before gating.
- Kikuri only: cargo `build-dir` is cephfs `/srv/stuff/cappy/cargo-build`, unmounted after reboot (`failed to create directory /srv/stuff/cappy`). Check `findmnt /var/srv` first; don't look for it on Cloud Runner.
- One cargo build/test at a time (memory-limited): queue with pueue on compatible hosts, serialise yourself elsewhere.
- Before done: run repo gate on exact commit (Rust: `cargo fmt`, clippy, tests); state skipped checks as skipped, not passes.

## Git

- Land by committing/pushing to the branch I name, not PRs, unless I ask.
- Rewrite history only when I ask; then `--force-with-lease`.
- Leave checkouts clean: commit/delete scratch files, no untracked leftovers.
- Public GitHub/Tangled commits: as `Cappy Ishihara <cappy@fyralabs.com>` (never kaguya), with trailer `Assisted-by: <model>`.
- Commit messages: Conventional Commits (https://www.conventionalcommits.org/en/v1.0.0/) — `<type>(<scope>): <subject>`, `BREAKING CHANGE:` in footer; `Assisted-by:` goes below it.
