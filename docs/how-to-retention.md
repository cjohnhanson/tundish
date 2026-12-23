<!-- metadata
title: "How to set queue retention limits"
description: "Limit stored items by count or age and check for retention loss"
type: guide
-->

# How to set queue retention limits

Set how many items a queue keeps and when old items expire.
A queue groups items. You need [tundish](getting-started.md#installation) and its configuration file.
Use your queue's name instead of `logs` below.

## Inspect the queue

Check its count, retained items, and subscriber progress:

```console
$ tundish list
...

$ tundish list logs --limit=-1
...

$ tundish status
...

```

A subscription sets delivery rules; a subscriber names its reader.
Status shows each subscriber's [position](what-is-tundish.md#queues-and-subscriptions) and unread count.

## Choose and apply the limits

`max_items` protects unread items only while a subscriber is bound to their subscription.
It does not protect parked items or items delivered under `share all`, even if [unacked](what-is-tundish.md#acks-and-leases).
A lease temporarily claims work; parked items exhaust their allowed leases.
`max_age` removes old items even if unread or leased.

Merge your limits into `~/.config/tundish/config.yml`, preserving its database setting and other queues.
Create the file and its parent directory if absent.

```yaml
format: 1
queues:
  logs:
    max_items: 10000
    max_age: 7d
```

A queue absent from the configuration keeps 10000 items by default; a named queue gets only its listed limits.
An entry of `{}` sets neither. See [Configuration](cli-reference.md#configuration).

```console
$ tundish check
ok

```

An unknown key exits 2 and names its file, key, and line. Correct it, then repeat the check.

## Check the limits

Limits take effect on the next publication to that queue.
After your publisher adds an item, repeat the list and status commands above.

If the count exceeds `max_items`, check `unread` in status.
[Open leases](cli-reference.md#delivery-rules) also hold retention under `share one`; no command lists them.

For `max_age: 7d`, compare each `created_at` with the publication time minus 604800 seconds.
No item older than that cutoff remains after publication.

## Check for retention loss

Without a bound subscriber, removals go uncounted; a later subscriber sees `dropped=0`.
Otherwise, status keeps the pending count in `dropped`. Check the subscriber's next pull, as in this age-expiry output:

```text
tundish: subscription=alerts subscriber=reviewer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=1 lease=0
[alerts#15] {"n":2}
```

`dropped=1` reports one matching unread item lost to retention. It also counts items removed under open leases with `share one`.
A pull reports the count once and resets it.
