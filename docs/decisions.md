---
type: Decision Log
title: Decisions
description: Decisions about the project, with who made them and why.
tags: [decisions]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:29:23Z" }
---

# Decisions

## D-001: Project docs are an Open Knowledge Format (OKF) v0.3 bundle in docs/

- **Date:** 2026-12-30
- **Status:** Accepted
- **Decided by:** owner
- **Decision:** `docs/` is an OKF v0.3 bundle. Every page has `type`, `title` and `description` frontmatter and an entry in
  [the index](index.md).
- **Why:** The owner wants a standard format that agents can read.
- **Affects:** everything in `docs/`.

## D-002: ws is held at a fixed version until Cloudflare's tools update

- **Date:** 2026-12-31
- **Status:** Accepted, temporary
- **Decided by:** Claude, when the owner asked to clear the security alerts
- **Decision:** An override replaces `ws` 8.23.1, and only that exact version, with 8.23.4.
- **Why:** `wrangler` brings in exactly 8.23.1, which has known vulnerabilities, so Dependabot can't update it. Only tooling
  uses it; the app doesn't include it. Drop the override once `wrangler` moves on; a weekly check in the owner's
  `github-triage` repository opens an issue when that happens.
- **Affects:** `pnpm-workspace.yaml`, `pnpm-lock.yaml`
