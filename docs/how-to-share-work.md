<!-- metadata
title: "How to share queued work among agents"
description: "Assign work through leases, retry abandoned items, and resolve parked items"
type: guide
-->

# How to share queued work among agents

Give each item one current lease, a temporary claim, and retry work that receives no ack.
An ack records responsibility and ends retry.
You need [tundish](getting-started.md#installation) and agents using the same database.

## Create the shared subscription

A queue groups items. A subscription sets delivery rules; each subscriber names an agent.
With `--queue`, subscribing replaces all rules.
Use a new name if `review-work` serves another task.
Set a lease longer than the work takes:

```console
$ tundish subscribe review-work --as reviewer --queue reviews --share one --consume on-ack --limit 1 --lease 10m --max-attempts 3
created review-work
bound reviewer to review-work
rules: {"queue":"reviews","select":"since_last_read","limit":1,"consume":"on_ack","share":"one","lease":600,"max_attempts":3,"start":"all"}

$ tundish subscribe review-work --as maintainer
bound maintainer to review-work
rules: {"queue":"reviews","select":"since_last_read","limit":1,"consume":"on_ack","share":"one","lease":600,"max_attempts":3,"start":"all"}

```

## Pull and ack each item

Publish work, then pull once per agent:

```console
$ tundish publish reviews '{"pr":41}'
1

$ tundish publish reviews '{"pr":42}'
2

$ tundish pull review-work --as reviewer
tundish: subscription=review-work subscriber=reviewer delivered=1 more=1 unacked=0 parked=0 errors=0 dropped=0 lease=600
[reviews#1] {"pr":41}

$ tundish pull review-work --as maintainer
tundish: subscription=review-work subscriber=maintainer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=0 lease=600
[reviews#2] {"pr":42}

```

A pull prints and leases one item. Finish before its lease ends, then ack.
Use the delivered ids below; existing database items can change them:

```console
$ tundish ack 1 --as reviewer --subscription review-work
acked 1

$ tundish ack 2 --as maintainer --subscription review-work
acked 2

$ tundish list reviews --unacked --subscription review-work --limit=-1
```

## Handle an expired lease

If work stops before ack, the next pull retries the item before new work.
A late ack succeeds unless another subscriber holds a live lease or already acked it.
Then ack exits 3 and names that subscriber. Leave the item to them.

The [tundish agent skill](https://github.com/cjohnhanson/tundish/blob/main/skills/tundish/SKILL.md) prescribes ack before work, which ends retry immediately.
See [Acks and leases](what-is-tundish.md#acks-and-leases).

## Inspect and resolve parked work

Parked items remain unacked after exhausting their allowed leases.

These steps apply to the subscription created above, with `start all`, `share one`, `on-ack`, and no filter throughout.

1. Stop publication and automatic pulls. Let agents finish and ack.
2. If a delivered item remains unacked, wait the longest reported `lease=` duration after the last pull. Here, that is 600 seconds.
3. Run `tundish status`. While `unread` exceeds zero, pull, finish, ack, and check status again. Repeat step 2 only for items nobody acks.
4. Run `tundish list reviews --unacked --subscription review-work --limit=-1`.

With `unread=0` and no live leases, compare the list's count with `parked=` in status.
Equal counts identify the parked items. If they differ, the list holds other items too; do not republish them all.
No command lists live leases or only parked items. See [Delivery rules](cli-reference.md#delivery-rules) for what an unacked list holds.

Inspect the listed id with `tundish show <id>`. If resolved, run `tundish ack <id> --as reviewer --subscription review-work`.
To retry, run `tundish publish reviews '<payload>'` with its payload. Save the new id, then ack the old item.

Check `tundish status` for the lower parked count and `tundish show <new-id>` for replacement work.
