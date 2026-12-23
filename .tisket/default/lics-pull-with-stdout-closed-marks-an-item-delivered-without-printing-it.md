---
title: pull with stdout closed marks an item delivered without printing it
status: todo
priority: '2'
assignee: null
due_date: null
labels: []
depends_on: []
created: 2026-12-23T04:02:42Z
updated: 2026-12-23T04:02:42Z
---

`tundish pull` with stdout closed exits 0 and marks an item delivered without printing it. The next pull returns nothing, so the subscriber loses the item without an error.

## Cause

`finish()` in `src/store.rs` writes and flushes the batch before committing its delivery:

```rust
out.write_all(text.as_bytes())?;
out.flush()?;
if opts.deadline.is_some_and(|d| Instant::now() >= d) {
    return Err(Error::Deadline); // the transaction drops and rolls back
}
tx.commit()?;
```

With stdout closed, the write and flush return no error, so the commit runs. Why they report success is not established. The first step of the fix is to identify that cause. No test in `tests/*.rs`, `tests/python`, or `tests/missouri` pulls with stdout closed.

## Reproduction (main at de3d353)

1. Build the source. Use a temporary `HOME` and explicit `--db` and `--config` paths for every invocation below.
2. Create one on-read subscription named `reader` for `inbox`, then publish one JSON item to that queue.
3. Run `tundish pull inbox --as reader >&-` with those paths. It exits 0 and prints nothing on stderr.
4. Run `tundish pull inbox --as reader` with the same paths and stdout open. It delivers nothing. The first pull marked the item delivered without printing it.

## Acceptance

- A pull with stdout closed exits non-zero and leaves the item available to the same subscriber's next successful pull.
- A regression test closes stdout for the pull and checks both its non-zero exit and delivery of the same item on the next pull.
