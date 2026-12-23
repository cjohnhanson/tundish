<!-- metadata
title: "Getting started with tundish"
description: "Install tundish, publish one item, pull it, and record its ack"
type: tutorial
-->

# Getting started with tundish

Publish a review request, receive it, and record responsibility for it.
You need macOS or Linux and a shell.

## Installation

If tundish is absent, install it with [uv](https://docs.astral.sh/uv/getting-started/installation/):

```sh
uv tool install tundish
```

Check the installed version:

```console
$ tundish --version
tundish 0.1.2

```

## Publish an item

An item holds JSON; its key is an optional label.
A queue groups items; a subscription sets its delivery rules.

Timestamps reflect publication time.

```console
$ tundish publish tutorial-reviews --key review:42 '{"text":"Review PR 42"}'
1

```

## Subscribe

A subscriber is a stable name for the reader, here `reviewer`.
An ack records responsibility for an item.

```console
$ tundish subscribe tutorial-inbox --as reviewer --queue tutorial-reviews --consume on-ack
created tutorial-inbox
bound reviewer to tutorial-inbox
rules: {"queue":"tutorial-reviews","select":"since_last_read","consume":"on_ack","share":"all","lease":600,"max_attempts":3,"start":"all"}

```

## Pull the item

A pull prints items and records delivery:

```console
$ tundish pull tutorial-inbox --as reviewer
tundish: subscription=tutorial-inbox subscriber=reviewer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=0 lease=0
[tutorial-reviews#1] review:42 {"text":"Review PR 42"}

```

`[tutorial-reviews#1]` identifies queue `tutorial-reviews`, item `1`.

## Ack and check the item

Ack the delivered id; existing database items can change it from `1`:

```console
$ tundish ack 1 --as reviewer --subscription tutorial-inbox
acked 1

$ tundish show 1
{
  "id": 1,
  "queue": "tutorial-reviews",
  "key": "review:42",
  "payload": {
    "text": "Review PR 42"
  },
  "created_at": 1767225600,
  "acks": [
    {
      "subscription": "tutorial-inbox",
      "owner": "reviewer",
      "at": 1767225600
    }
  ]
}

```

The `acks` entry names `reviewer` as the owner. Pull again; nothing prints:

```console
$ tundish pull tutorial-inbox --as reviewer
```

To receive items during agent work, [deliver items into an agent session](how-to-gaff.md).
