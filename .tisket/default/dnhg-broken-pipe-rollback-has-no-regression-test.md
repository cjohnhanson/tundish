---
title: broken-pipe rollback has no regression test
status: todo
priority: '3'
assignee: null
due_date: null
labels: []
depends_on: []
created: 2026-12-23T04:02:48Z
updated: 2026-12-23T04:02:48Z
---

`tundish pull` preserves an item when its output fails with a broken pipe, but no test protects that behavior. Moving the delivery commit before the write could make a failed pull consume the item without a test catching the regression. Issue lics covers the closed-stdout case.

## Cause

`finish()` in `src/store.rs` writes and flushes the batch before committing the delivery transaction. A broken-pipe error returns before the commit, and the transaction rolls back. No test in `tests/*.rs`, `tests/python`, or `tests/missouri` pulls with a failing writer.

The `pull` help in `docs/cli-reference.md` already documents rollback when a deadline passes before the commit: the pull rolls back and exits 1. The broken-pipe case needs a test of its own.

## Reproduction (main at de3d353)

1. Build the source. Use a temporary `HOME` and explicit `--db` and `--config` paths for every invocation below.
2. Create one on-read subscription named `reader` for `inbox`, then publish one JSON item to that queue.
3. Run `(sleep 1; tundish pull inbox --as reader) | true`, passing those paths to tundish. The reader exits before the pull writes. The pull process exits 1, and stderr says `tundish: io: Broken pipe (os error 32)`.
4. Run `tundish pull inbox --as reader` with the same paths and stdout open. It delivers the same item. Nothing is lost.

## Acceptance

- A test pulls with a broken pipe and asserts that the pull process exits 1.
- The test asserts that the next successful pull by the same subscriber delivers the same item.
- The test fails if the delivery commit moves before the write.
