<!-- metadata
title: "Delivery and retention in tundish"
description: "How queues, subscriptions, acks, and leases work in one local database"
type: explanation
-->

# Delivery and retention in tundish

tundish is a local inbox for coding agents. Programs publish JSON items into queues, named groups of items.
An agent receives those items when a pull prints them and records delivery.
The publisher and agent do not need to run at the same time.

## Queues and subscriptions

An item has an id, a JSON payload, and a creation time.
Its optional key labels it within the queue, for example by Slack channel.
Repeated keys create separate items.

A subscription defines how to read one queue. Its filter selects items; its template formats their text.
Separate subscriptions can read the same queue with different [filters and templates](how-to-filter-and-format.md).

A subscriber is a stable name for a reader, such as `reviewer`.
Its position records how far pulls have advanced through the queue and survives the agent session.
With `share all`, each subscriber has its own position.
With `share one`, all subscribers use the subscription's position, so they divide the work.

A pull moves the position past new items it evaluates, including items the filter rejects or fails to evaluate.
Changing a filter does not bring earlier items back.
The `latest` rule skips older unseen items to deliver a recent digest.

## Acks and leases

The `share` rule determines who receives an item; `consume` determines whether delivery is enough or an ack is required.
An ack records responsibility within one subscription.

| Share | Consume | Delivery and responsibility |
| --- | --- | --- |
| `all` | `on-read` | Each subscriber receives each selected item once. No ack is needed. This is the default. |
| `all` | `on-ack` | Each subscriber receives each selected item once. The first ack records responsibility. |
| `one` | `on-read` | One subscriber receives each selected item. The pull records its ack. |
| `one` | `on-ack` | A pull gives one subscriber a lease, a temporary claim. An expired lease permits retry before ack. |

Only `share one` with `on-ack` retries work after delivery.
While the lease holds, every pull skips that item, including the holder's pulls.
If the lease expires without an ack, a later pull retries the item before new work.
A retry does not evaluate the filter again.

Ack timing determines what happens if the agent stops.
An ack before work records responsibility and ends automatic retry immediately.
The [tundish agent skill](https://github.com/cjohnhanson/tundish/blob/main/skills/tundish/SKILL.md) uses this timing.
An ack after work preserves retry while the work remains unfinished, provided the lease lasts long enough.
The [shared-work guide](how-to-share-work.md) uses ack after work.

Acks and leases govern tundish's records; they cannot stop or undo an agent's external actions.
A lease that expires during work lets another agent receive the same item.

An ack after lease expiry succeeds if no other subscriber has acquired a live lease or acked the item.
A subscriber can list unacked items and ack them without pulling.
Under `share one`, this takes the item from every other subscriber, even after another subscriber's lease expires.
Another subscriber's live lease prevents the ack. Under `share one`, no pull delivers the acked item again.
Acks are records of responsibility, not proof that work finished.

After the final allowed lease expires without an ack, a pull records the item as parked and stops retrying it.
A parked item remains available for inspection until retention removes it.
Publishing its payload again creates a new item.
An ack resolves the old parked item and lowers the parked count.

Each subscription owns its acks and leases independently of other subscriptions on the same queue.

## One local database

An agent hook runs a command at an event, such as the end of a tool batch.
A publish or pull opens the SQLite database, completes its operation, and exits.
SQLite keeps items, rules, positions, acks, and leases between those processes.

Writes use transactions, so concurrent pulls share one stored view of positions and claims.
The publisher and agent reach the same file through the same user's configuration.

A server could wait for incoming messages; tundish needs no server or daemon.
[gaff](how-to-gaff.md) is a hook runner; its handler pulls at agent events.
An idle agent receives nothing until another event triggers the handler.
A delivery interval determines when a subscription is due; it does not create a timer process.

The [Slack receiver](how-to-slack.md) holds its own connection and publishes locally.

## Delivery and repeated output

Printing and recording delivery cannot happen as one operation.
Recording delivery first would let a failure before printing hide an item from its reader.

Instead, tundish prints and flushes the output before committing delivery.
A failure between those steps leaves items unread, so a later pull can print them again.

A gaff handler also has a deadline.
If it passes before commit, tundish rolls back and gaff discards the failed handler's output.
A later pull can deliver the items.

## Retention

Retention removes stored history when a program publishes to the queue.
An idle queue does not trim items at the instant they reach an age limit.

A subscription needs a bound subscriber to protect unread items or leases from count limits.
After readers advance, a later publication removes the excess.
Without subscribers, the count limit keeps only the newest items.

An ack does not protect an item from retention.
Under `share all`, a delivered item has passed the read position even if nobody has acked it.
Under `share one`, the count limit protects open leases, expired or not, on items neither acked nor parked.
All items from the lowest open lease onward stay protected, so the queue can exceed its limit.
An ack or parking ends that lease's protection.

An age limit removes old items despite unread positions or open leases.
This limits history at the cost of possible work loss.
The next pull reports matching unread losses as `dropped`, including open leases removed under `share one`.
It reports each loss count once.

The [retention guide](how-to-retention.md) shows how to set limits and check for loss.
