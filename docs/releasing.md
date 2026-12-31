---
type: Playbook
title: Releasing
description: How to bump the version, tag it, and publish the Windows installer.
tags: [releases]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:29:23Z" }
---

# Releasing

1. On a clean `main`, run `pnpm run release 0.2.0` with the new version. Add `--dry-run` to only run the checks.
   `scripts/release.sh` sets the version in `package.json`, `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml`, refreshes
   `Cargo.lock`, commits, and creates the tag. It pushes nothing.
2. Push: `git push origin main --follow-tags`.
3. The `v*.*.*` tag starts `.github/workflows/release.yml`, which builds on Windows and leaves a **draft** GitHub release.
4. Publish the draft on GitHub.
5. Add an entry to [Release History](RELEASES.md).

To undo before pushing: `git tag -d v0.2.0 && git reset --hard HEAD~1`.
