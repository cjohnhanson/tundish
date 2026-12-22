<!-- metadata
title: "How to deliver items into an agent session with gaff"
description: "Configure a gaff handler and check delivery at an agent hook"
type: guide
-->

# How to deliver items into an agent session with gaff

Use gaff, a hook runner, to deliver queued items after an agent's tool batch.
You need [tundish](getting-started.md#installation), [gaff](https://github.com/cjohnhanson/gaff#installation), and Claude Code on the same machine.

## Prepare the agent host

Run the publisher, handler, and agent as the same user with the same [database configuration](cli-reference.md#configuration).
Use an absolute database path if configured.

In the directory where the agent will start, register the hooks:

```console
$ gaff init --host claude-code
gaff hooks registered in .claude/settings.local.json

```

## Create the subscription

A subscription sets delivery rules for a queue, a named group of items.
The subscriber `reviewer` identifies the receiving agent.
`on-ack` requires an ack to record responsibility.

For a separate task, use unused subscription and subscriber names throughout, including in `handlers.yml`.
With `--queue`, existing rules reset; see [Subscription rules](cli-reference.md#subscription-rules).

```console
$ tundish subscribe inbox --as reviewer --queue slack --consume on-ack
created inbox
bound reviewer to inbox
rules: {"queue":"slack","select":"since_last_read","consume":"on_ack","share":"all","lease":600,"max_attempts":3,"start":"all"}

```

## Add the handler

Find the executable:

```sh
command -v tundish
```

Create `~/.config/gaff/handlers.yml` and its parent directory if absent; otherwise add the entry to its `handlers` list.
Replace the command path with the absolute path printed above.
`--due` pulls every subscription of `reviewer` whose delivery interval has passed.

```yaml
handlers:
  - name: tundish
    command: [/absolute/path/to/tundish, pull, --due, --as, reviewer]
    events: [tool_batch, stop]
    every: {tool_calls: 1}
    timeout_ms: 400
    max_bytes: 1024
```

## Allow the handler in the working directory

From a human terminal in that directory, grant trust and check the handler:

```console
$ gaff trust
this directory may now run handlers: [CWD]
consent is per directory. Another directory needs its own `gaff trust`.

$ gaff check --handlers
ok   tundish -> /absolute/path/to/tundish pull --due --as reviewer

$ gaff doctor
config:  absent (.gaff/gaff.yml)
...
hooks:   registered (local (7)), all 7 events
guards:  NONE ACTIVE — the config did not load
         Every refusal is off until the config parses.
handlers: 1 declared; this directory is trusted
  ok  tundish -> /absolute/path/to/tundish pull --due --as reviewer

```

Confirm registered hooks and a trusted directory. Each subdirectory needs trust.
Handlers need no `.gaff/gaff.yml`; the absent-config and inactive-guards lines do not prevent handler delivery.

## Check delivery

Start the agent there. Publish from another terminal with the same user and database configuration.
The key `slack:C123` labels the channel.

```console
$ tundish publish slack --key slack:C123 '{"text":"Review PR 42"}'
1

```

Ask the agent to run `pwd`. A due subscription adds this context:

```text
[gaff:handler:tundish]
tundish: subscription=inbox subscriber=reviewer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=0 lease=0
[slack#1] slack:C123 {"text":"Review PR 42"}
```

Give the agent the [tundish skill](https://github.com/cjohnhanson/tundish/blob/main/skills/tundish/SKILL.md) for reading batches and acking items.
Before starting work, the agent acks the id from `[queue#id]`; existing items can change this id:

```console
$ tundish ack 1 --as reviewer --subscription inbox
acked 1

```

## Find missing delivery

If nothing arrives, check status:

```console
$ tundish status
inbox	reviewer	queue=slack	cursor=0	unread=1	next_at=0	dropped=0	errors=0	parked=0	last_error=

```

The position records progress through the queue; status prints it as `cursor`.
`unread=0` means no new items wait. A future `next_at` holds delivery until that Unix time.

A manual pull consumes pending delivery; the hook cannot deliver those items again under these rules.
Run the handler's command, `/absolute/path/to/tundish pull --due --as reviewer`, using its configured executable path.
Publish another item before checking the hook again.

## Set delivery limits

After checking delivery, set a five-minute interval.
This command replaces all rules. Include flags for every filter, template, share rule, or limit you need to keep:

```console
$ tundish subscribe inbox --as reviewer --queue slack --consume on-ack --every 5m
replaced the rules of inbox
rules: {"queue":"slack","select":"since_last_read","consume":"on_ack","share":"all","every":300,"lease":600,"max_attempts":3,"start":"all"}

```

Keep gaff's `max_bytes` equal to tundish's output limit, 1024 bytes by default.
An idle session waits for a hook event. See [Due pulls](cli-reference.md#due-pulls).
