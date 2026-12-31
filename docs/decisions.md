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
