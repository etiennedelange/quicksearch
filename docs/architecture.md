---
type: Architecture
title: Architecture
description: How a search runs, how the filename index is built and kept current, and which commands and events join the two halves of the app.
tags: [tauri, rust, search, index]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:29:23Z" }
---

# Architecture

The [README](../README.md#how-it-works) explains the two search paths and names the main files. This page covers what you
need to know before changing them.

## A search, step by step

1. `src/app.js` waits for typing to pause, then calls the `search` command.
2. `search::start` raises the **generation** number, kills the previous search's `rg`, and emits `qs-begin`. Queries under
   three characters stop here.
3. A worker thread runs the mode: `files`, `folders`, `both`, or content search.
4. Rows arrive in `qs-batch` events. `qs-done` ends the search; `qs-error` and `qs-warning` carry messages.

Each of these events carries its generation. The front end drops events from an older one, so a superseded search can never add rows.

`cancel_search` stops only the query. Hiding the window goes through `SearchState::cancel`, which also stops an index build
that hasn't finished. A finished index is kept.

## The filename index

| File in `src-tauri/src/` | Role |
| --- | --- |
| `filecache.rs` | The in-memory index and its states: `Empty`, `Loading`, `Building`, `Ready` |
| `index_service.rs` | One worker thread that puts every index change in order |
| `index_store.rs` | The saved catalog, `filename-index.sqlite3` in the app data folder |
| `index_watcher.rs` | Filesystem changes, grouped over 500 ms |

- **Start:** the saved catalog is loaded first. `rg --files` runs only if there is no usable catalog.
- **Catalog identity:** a catalog is used only if it covers every active root and was made with the same excluded folders,
  ripgrep version and `rg` arguments.
- **Epochs:** changing the roots raises the service's epoch, so commands queued for the old settings are ignored.
- **Lost events:** if the watcher overflows, the service asks for a full rescan.
- **Periodic refresh:** the timer rescans only while the watcher is not healthy on every root.

## Settings

`config.rs` reads and writes `config.json` next to the executable. Change it with `config::update` or `try_update`: they hold
the lock across the whole read and write, and several threads save to the file. Keys the app doesn't know are kept.

## Processes

Start programs through `platform/subprocess.rs`, so no console window flashes. The `rg` processes for searches and index
scans go in a job object that ends them when the app exits.

## Front end

`src/` is three plain files with no build step, using the `window.__TAURI__` global. The window starts hidden; `app.js` calls
`frontend_ready` after its first render to show it, and a two-second timer in `main.rs` shows it if that call never comes.
`scripts/screenshots/mock.js` replaces the backend for screenshots.
