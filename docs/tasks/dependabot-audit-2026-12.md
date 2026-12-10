# Task: Resolve website dependency advisories and organize Dependabot PRs

## Checkpoint

- Updated: 2026-12-10, America/Sao_Paulo
- State: in progress
- Branch: `codex/dependabot-audit-fixes`, based on `3ac82ddc1736d17737c58b0d94935a973f7c38a9`
- Working tree: website lockfile, scoped dependency overrides and security documentation.

## Goal and boundaries

Resolve the website audit findings and integrate verified Dependabot updates. The owner asked to see changes before opening a PR. Preserve user data and avoid releases unless separately requested.

## Decisions and changes

Updated `cross-spawn` to 7.1.2 and the existing `minimatch` override to 11.0.12. Added a `css-what` 8.1.0 override because current consumers request vulnerable older majors. The latter crosses declared compatibility ranges and requires full website tests. See [website security](../../website/SECURITY.md).

## Verification

The lockfile audit returned zero findings. Full website checks and the combined Dependabot changes are pending.

## Next action

Complete the local website checks. Show the owner the changes, open the focused PR and verify application and documentation CI for the exact head before merging. Recheck current Dependabot PR heads and CI before integrating them.

## Cleanup

A scoped Node 24.22.2 installation and check log are in `manga2ink-audit-_7bypqjb` under the Windows temporary directory. Remove task-owned scratch output after verification, preserving project data and other worktrees.
