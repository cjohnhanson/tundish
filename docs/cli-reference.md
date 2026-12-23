<!-- metadata
title: "tundish reference"
description: "Commands, subscription rules, configuration, output, and Python publishing"
type: reference
-->

# tundish reference

A queue groups JSON items. A subscription sets delivery rules; a subscriber names a reader.
Pulls print items and record delivery. Acks record responsibility; leases temporarily claim items.

<!-- Begin generated CLI help: cargo test --test docs -->

## tundish

```text
A local inbox that agents subscribe to

Usage: tundish <COMMAND>

Commands:
  publish      Publish one JSON item to a queue; print its id
  subscribe    Bind a subscriber to a subscription; with --queue, create or replace it
  unsubscribe  Unbind a subscriber
  pull         Print the next batch for a subscriber and mark it delivered
  ack          Ack an item by id
  show         Print one item as JSON
  list         List queues, or the items in one queue
  status       Print every subscription and subscriber position
  check        Check the config and every subscription's expressions
  prime        Print what tundish is and how to use it, for an agent's context
  docs         Read the bundled documentation
  help         Print this message or the help of the given subcommand(s)

Options:
  -h, --help
          Print help (see a summary with '-h')

  -V, --version
          Print version

Exit codes:
  0  Success, including a pull with nothing to print
  1  An error: invalid JSON, an expression that fails to compile in
     subscribe or pull, a database or I/O error, a missed deadline, or a
     failed docs request
  2  A usage error: bad arguments, config, names, or rule values; a rule
     that fails `check`; an unknown subscription in subscribe, pull, or ack;
     a missing binding; a missing item; a database from a newer tundish
  3  An ack met another subscriber's ack or live lease
```

## tundish publish

```text
Publish one JSON item to a queue; print its id

Publishing also applies the queue's retention limits, in the same transaction: the limits the config
sets for the queue, or 10000 items for a queue the config does not name. Reusing a key adds another
item; it does not replace or deduplicate.

Usage: tundish publish [OPTIONS] <QUEUE> [JSON]

Arguments:
  <QUEUE>
          The queue; it needs no setup, and the name cannot be empty

  [JSON]
          The item, any JSON value; read from stdin when omitted

Options:
      --key <KEY>
          A label to filter on, such as `slack:C123`

  -h, --help
          Print help (see a summary with '-h')
```

## tundish subscribe

```text
Bind a subscriber to a subscription; with --queue, create or replace it

With --queue, creates the subscription or replaces all its rules; a rule flag left out takes its
default. Rule flags need --queue. Without --queue, binds the subscriber to an existing subscription
and changes no rule. For a subscriber already bound, that prints only the stored rules.

Prints up to three lines, in this order. First, when --queue is given, one of:

- `created <name>`, for a new subscription

- `replaced the rules of <name>`, when --queue names its queue

- `moved <name> from <queue>; its positions, acks, and leases were reset`, when --queue names
another queue

Then `bound <subscriber> to <name>` when this call made the binding, and last, always, `rules: <the
stored rules as JSON>`.

Moving a subscription to another queue resets its positions and removes its acks and leases.

Usage: tundish subscribe [OPTIONS] --as <SUBSCRIBER> <NAME>

Arguments:
  <NAME>
          The subscription: 1 to 64 of A-Z a-z 0-9 . _ : -

Options:
      --as <SUBSCRIBER>
          The subscriber: a stable name, such as an agent's role

      --queue <QUEUE>
          Create or replace the subscription on this queue

      --filter <FILTER>
          A jaq expression per item; the item matches when any output is truthy [default: every item
          matches]

      --select <SELECT>
          Which unseen items a pull takes; `latest` needs --limit and refuses --share one [default:
          since-last-read]

          Possible values:
          - since-last-read: Every unseen item, oldest first
          - latest:          The newest unseen items up to --limit; older unseen items are skipped

      --limit <LIMIT>
          The most items one pull delivers, at least 1 [default: no limit]

      --consume <CONSUME>
          When an item counts as done [default: on-read]

          Possible values:
          - on-read: Delivery is enough
          - on-ack:  An item stays open until a subscriber acks it

      --share <SHARE>
          Who gets an item [default: all]

          Possible values:
          - all: Every subscriber gets every item
          - one: Each item goes to one subscriber

      --every <EVERY>
          Minimum time between deliveries for `pull --due`, per subscriber: 90, 30s, 10m, 2h, 1d
          [default: none]

      --template <TEMPLATE>
          A jaq expression per item that yields the printed text [default: `[queue#id] key payload`]

      --lease <LEASE>
          How long a lease holds under --share one and --consume on-ack [default: 600s]

      --max-attempts <MAX_ATTEMPTS>
          Leases before an item is parked, at least 1 [default: 3]

      --start <START>
          Where reading starts [default: all]. Under --share all, it applies to each new subscriber.
          Under --share one, it sets the shared position when --queue creates or moves the
          subscription

          Possible values:
          - all: Every item still retained
          - new: Only items published after the start is set

  -h, --help
          Print help (see a summary with '-h')
```

## tundish unsubscribe

```text
Unbind a subscriber

Removes the binding and its read position, and prints `unbound <subscriber> from <name>; its read
position was removed`. The subscription stays, even with no subscriber left. An absent binding exits
2.

Usage: tundish unsubscribe --as <SUBSCRIBER> <NAME>

Arguments:
  <NAME>
          The subscription

Options:
      --as <SUBSCRIBER>
          The subscriber to unbind

  -h, --help
          Print help (see a summary with '-h')
```

## tundish pull

```text
Print the next batch for a subscriber and mark it delivered

Each subscription that prints anything starts with a status line, then one line per item. The batch
prints and flushes before the delivery commits, so a failure in between can repeat items on the next
pull.

When GAFF_TIMEOUT_MS holds a number of milliseconds, tundish keeps a quarter of it, at most 100 ms,
for exit and flush. If the rest passes before the commit, the pull rolls back and exits 1. The same
deadline bounds how long any command waits for a locked database.

Usage: tundish pull [OPTIONS] --as <SUBSCRIBER> [NAME]

Arguments:
  [NAME]
          The subscription; omit with --due

Options:
      --due
          Pull every subscription of this subscriber whose `every` window has passed

      --as <SUBSCRIBER>
          The subscriber pulling

      --max-bytes <MAX_BYTES>
          The byte budget for the printed batch, at least 400
          
          [default: 1024]

  -h, --help
          Print help (see a summary with '-h')
```

## tundish ack

```text
Ack an item by id

Prints `acked <id>` for the first ack in the subscription and for a repeat by the same subscriber,
and removes the lease. When another subscriber holds the item, exits 3 and prints `already acked by
<owner> at <unix time>` or `leased by <owner> until <unix time>`.

Exits 2 for a missing item, a subscriber with no subscription on the item's queue, more than one
such subscription without --subscription, or a --subscription the subscriber does not hold or that
reads another queue.

Usage: tundish ack [OPTIONS] --as <SUBSCRIBER> <ID>

Arguments:
  <ID>
          The item id, from `[queue#id]` in a pull

Options:
      --as <SUBSCRIBER>
          The subscriber that takes the item

      --subscription <SUBSCRIPTION>
          The subscription to ack in; needed when the subscriber holds more than one on the item's
          queue

  -h, --help
          Print help (see a summary with '-h')
```

## tundish show

```text
Print one item as JSON

Prints the item as indented JSON, with an `acks` array when any subscription has acked it. A missing
item exits 2.

Usage: tundish show <ID>

Arguments:
  <ID>
          The item id

Options:
  -h, --help
          Print help (see a summary with '-h')
```

## tundish list

```text
List queues, or the items in one queue

Without a queue, prints each queue that holds items and its item count, separated by a tab; the
other options then change nothing. With a queue, prints one JSON item per line: the newest --limit
items, in order from oldest to newest. Listing moves no position.

Usage: tundish list [OPTIONS] [QUEUE]

Arguments:
  [QUEUE]
          The queue whose items to print

Options:
      --unacked
          Only items no subscription has acked, or with --subscription, items that subscription has
          not acked

      --subscription <SUBSCRIPTION>
          With --unacked, the subscription whose acks count. The name is not checked: an unknown
          name holds no ack, so every item prints

      --limit <LIMIT>
          The newest N items; 0 prints none, and `--limit=-1` prints every item (`--limit -1` is a
          usage error)
          
          [default: 50]

  -h, --help
          Print help (see a summary with '-h')
```

## tundish status

```text
Print every subscription and subscriber position

Prints one tab-separated line per binding, by subscription then subscriber: `<subscription>
<subscriber> queue= cursor= unread= next_at= dropped= errors= parked= last_error=`. `last_error` is
the most recent filter error as a JSON string, or empty.

Usage: tundish status

Options:
  -h, --help
          Print help (see a summary with '-h')
```

## tundish check

```text
Check the config and every subscription's expressions

Prints `ok`, or names the first subscription whose rules fail and exits 2.

Usage: tundish check

Options:
  -h, --help
          Print help (see a summary with '-h')
```

## tundish prime

```text
Print what tundish is and how to use it, for an agent's context

The text depends only on the binary; it opens no database and reads no config.

Usage: tundish prime

Options:
  -h, --help
          Print help (see a summary with '-h')
```

## tundish docs

```text
Read the bundled documentation

Without a topic, lists the pages. --all cannot accompany a topic. An unknown topic, a search with no
query, or a search with no match exits 1.

Usage: tundish docs [OPTIONS] [TOPIC] [QUERY]

Arguments:
  [TOPIC]
          Topic slug to show, or "search" to search the docs

  [QUERY]
          Search query (when topic is "search")

Options:
  -a, --all
          Print every page whole, in one stream

  -h, --help
          Print help (see a summary with '-h')
```

<!-- End generated CLI help -->

## Item

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | Integer | Item id, unique across all queues in the database. |
| `queue` | String | Queue name. |
| `key` | String or null | Optional label set by the publisher, such as `slack:C123`. |
| `payload` | JSON | Published value. Object key order stays unchanged. |
| `created_at` | Integer | Creation time in Unix seconds. |

Filters and templates receive this object.
`show` and `list` also include an `acks` array when any subscription has acked the item.
Each entry contains `subscription`, `owner`, and `at`, the ack time in Unix seconds.

## Subscription rules

Subscription and subscriber names contain 1 to 64 characters from `A-Z a-z 0-9 . _ : -`.
An invalid name exits 2.

With `--queue`, `subscribe` creates or replaces all rules. Omitted flags take their defaults.
Without `--queue`, it binds the subscriber to the stored rules.

Replacing rules without changing queue or share keeps positions and claims.
A filter change does not revisit earlier items.
Changing from `share one` to `share all` clears leases and carries the shared position to already-bound subscribers.
Their pulls skip previously leased, unacked items. A subscriber bound afterward with `start all` receives those items.
Changing to `share one` starts from the lowest subscriber position.
Moving to another queue resets positions, acks, and leases.

`start all`, the default, includes retained items; `start new` starts after them.
Under `share all`, `start` applies to each new subscriber.
Under `share one`, it sets the position at creation or move; later subscribers join that position.

Durations are positive integers with an optional unit: `90`, `30s`, `10m`, `2h`, or `1d`.
A bare integer means seconds.

### Selection

`since-last-read` selects unseen items oldest first.
`latest` requires a limit and refuses `share one`.
It prints the newest N unseen matching items oldest first, then advances past the newest scanned item.

Each pull scans at most 1000 new items per subscription.
For `latest`, these are the newest 1000 unseen items.
If the byte budget stops a `latest` batch, the pull keeps the newest selected items that fit.
Skipped items do not return; the pull reports `more=0`.
[Due pulls](#due-pulls) describes batches with no room to deliver an item.

### Filters and templates

jaq evaluates jq expressions over JSON. Both expressions receive the item object, including `.payload`.
A filter matches when any output is truthy. Only `false` and `null` are false.
Expressions cannot read the environment or standard input, or call `halt` or `halt_error`.

Expressions compile at subscription creation or replacement. Compilation failure exits 1 without storing rules.
A filter error skips the item; the pull reports it in `errors` and resets the count.
Status keeps the latest error text in `last_error`.

A template joins multiple outputs with newlines. Strings print as text; other values print as JSON.
For `on-ack`, each item's text starts with `[queue#id] ` before the template output.
For `on-read`, template output prints as-is.
An empty result uses the default form.
A failed template uses the default form with ` (template error: <error>)` appended.
Template errors do not increment `errors`.

See [Filter items and format their text](how-to-filter-and-format.md) for examples and diagnosis.

## Delivery rules

| Share | Consume | Result after a successful pull |
| --- | --- | --- |
| `all` | `on-read` | Each subscriber sees each selected item once. |
| `all` | `on-ack` | Each subscriber sees each selected item once. The first ack in the subscription wins. |
| `one` | `on-read` | Each selected item goes to one subscriber. The pull records its ack. |
| `one` | `on-ack` | The pull leases each selected item to one subscriber. An expired lease permits retry. |

With `share one`, the subscription has one forward position for all subscribers.
It advances past evaluated new items, including items filtered out or skipped after a filter error.
A live lease does not block new work for other subscribers.

With `share one` and `on-ack`, a live lease hides the item from every subscriber, including its holder.
After expiry, a pull retries it before new items, within the item limit.
A retry does not evaluate the filter again.

An open lease belongs to an item neither acked nor recorded as parked, expired or not.
After the last allowed lease expires without an ack, `status` counts the item as parked.
A later pull records it as parked and reports it once in `parked=`.
Raising `--max-attempts` permits retry before that pull; afterward, it does not.
Parked items remain until retention removes them. An ack lowers their count; republishing the payload creates a new id.

`list --unacked --subscription <name>` lists retained queue items the subscription has not acked, up to `--limit`.
It includes items before `start new`, items skipped by `latest`, filters or filter errors, and unacked items delivered under either share mode.

Acks and leases belong to one subscription. Separate subscriptions on the same queue do not share claims.
An ack succeeds after lease expiry unless another subscriber holds a live lease or already acked the item.
A subscriber can list unacked items and ack them without pulling.
Under `share one`, this claims the item from every other subscriber, even after another subscriber's lease expires.
Another subscriber's live lease makes the ack exit 3. No later pull delivers an acked item under `share one`.
An early ack ends automatic retry before work starts.

`unsubscribe` removes the binding and its read position; it retains the subscription and its acks.
Rebinding under `share all` starts a position according to `start`.
Under `share one`, the subscription keeps its position.
No command deletes a subscription or an individual item.

See [Share queued work among agents](how-to-share-work.md) for ack timing and parked-item recovery.

## Due pulls

`pull --due --as <subscriber>` visits due subscriptions in order of `next_at`, then name.
A subscription is due when `next_at` is no later than the current time.
After delivery, `next_at` becomes the delivery time plus `--every`, or zero additional seconds without an interval.
A named pull ignores the interval but also updates `next_at` when it delivers items.
An empty pull or a status-only pull does not move `next_at`.

A due pull shares one transaction and byte budget across subscriptions; all delivery changes commit together.
Each subscription uses the remaining budget. Empty output uses none.

If the remaining budget cannot reserve a status line plus an item slice, the subscription prints nothing and stays due.
If it reserves that space but cannot fit the first item after earlier output, it reports `delivered=0 more=1`.
Its position stays unchanged. This also applies to `latest`.

The first item can be cut only without earlier subscription output, including status-only output.
A cut item ends with `… tundish show <id>` and counts as delivered.
Output stays within the budget, including status lines and newlines.
These rules also apply to named pulls, which read one subscription.

A bound subscriber with nothing due and nothing to report gets no output and exit 0.
A subscriber with no binding gets exit 2 and:

```text
tundish: <who> holds no subscription, so nothing can be due: tundish subscribe <name> --as <who>
```

See the [gaff guide](how-to-gaff.md) for delivery through hooks.

## Byte budget and status line

The default pull budget is 1024 bytes; the minimum is 400.
Each subscription that prints anything starts with a status line, followed by its items:

```text
tundish: subscription=<name> subscriber=<subscriber> delivered=<N> more=<0|1> unacked=<N> parked=<N> errors=<N> dropped=<N> lease=<seconds>
```

| Field | Meaning |
| --- | --- |
| `subscription` | Subscription name. |
| `subscriber` | Subscriber name from `--as`. |
| `delivered` | Items delivered in this batch. |
| `more` | 1 if scanning or delivery stopped early. A `latest` batch with delivered items skips older items and reports 0. |
| `unacked` | Earlier matching items delivered under `share all` with `on-ack` that nobody in the subscription acked. Otherwise 0. |
| `parked` | Items parked since the last report. |
| `errors` | Items whose filter failed since the last report. |
| `dropped` | Matching unread items removed by retention since the last report. Includes items removed under open leases with `share one`. |
| `lease` | Lease duration in seconds for delivered `share one`, `on-ack` items; otherwise 0. |

`unacked` appears as a nonzero count only alongside delivered items.
Earlier unacked items alone do not cause output.
The `parked`, `errors`, and `dropped` counts print once, even without items.
The reporting pull resets them.

Pulls stop at the item, byte, or scan limit.
Under `since-last-read`, matching items that do not fit wait for another pull.
When `more=1`, another named pull continues delivery.
See [Due pulls](#due-pulls) for budget allocation and truncation.

## Status fields

| Field | Meaning |
| --- | --- |
| `queue` | The subscription's queue. |
| `cursor` | Subscriber position under `share all`; subscription position under `share one`. |
| `unread` | Under `share all`, items after the position before filtering. Under `share one`, unacked items after the position plus expired leases awaiting retry. |
| `next_at` | Earliest time for a due pull, in Unix seconds. Starts at 0. |
| `dropped` | Retention losses not yet reported by a pull. Includes open leases removed under `share one`. |
| `errors` | Filter failures not yet reported by a pull. |
| `parked` | Current parked-item count, including items already reported by a pull. |
| `last_error` | Most recent filter error as a JSON string, or empty. |

Live leases and parked items do not contribute to `unread`.
For missing items, see [filter diagnosis](how-to-filter-and-format.md#find-why-an-item-did-not-arrive) and [retention loss](how-to-retention.md#check-for-retention-loss).

## Package commands

These commands are hidden from the main help:

| Command | Meaning |
| --- | --- |
| `tundish gen-man <dir>` | Write man pages into a directory. |
| `tundish gen-completions <shell>` | Print completions for `bash`, `elvish`, `fish`, `powershell`, or `zsh`. |

## Configuration

The config file is `~/.config/tundish/config.yml`.
Home comes from the passwd database; `HOME` and XDG variables do not change it.
Processes running as the same user share this configuration. An absent file uses defaults.

```yaml
format: 1
database: /path/to/tundish.db
queues:
  slack:
    max_items: 10000
    max_age: 7d
```

| Key | Default | Meaning |
| --- | --- | --- |
| `format` | Required in an existing file | Must be `1`. |
| `database` | `~/.local/state/tundish/tundish.db` | The user's database path. |
| `queues` | Empty map | Per-queue retention settings. |
| `queues.<queue>.max_items` | Unset for a named queue | Count limit, at least 1. |
| `queues.<queue>.max_age` | Unset | Age limit as a duration. Removes old items even if unread. |

A queue absent from `queues` gets `max_items: 10000` and no age limit.
A named queue gets only its specified limits. An entry of `{}` sets neither limit.
Paths are literal: `~` does not expand, and a relative database path starts from the command's working directory.
tundish sets no database file mode; the umask decides it.
With umask `022`, the file is `-rw-r--r--`, which permits every local user to read its payloads.

Unknown keys produce exit 2 with the file, key, and line.
Commands that read invalid configuration stop before their database operation.
`prime`, `docs`, and package-generation commands do not read configuration.
`check` prints `ok` for valid configuration and subscription expressions.

Retention runs when publishing to the queue, in the same transaction as the new item.
Only subscriptions with bound subscribers hold retention; parked items do not.
`max_items` can keep more than its limit while subscribers have unread items.
Under `share all`, it protects each subscriber's position.
Items already delivered can expire even if unacked.

Under `share one`, the count limit protects the shared position and the lowest open lease.
Items after the position and from that lease onward stay protected.
Removals without bound subscribers go uncounted; a later subscriber sees `dropped=0`.

`max_age` removes items older than its duration regardless of position or lease.
Matching unread items lost to retention contribute to `dropped`.
Under `share one`, items removed under open leases also count.
The count stays pending until a pull reports it once.

See [Set queue retention limits](how-to-retention.md) for configuration and verification.

## Python publishing

The `tundish` package exports `__version__` and `publish`, which calls Rust in the same process:

```python
tundish.publish(queue, payload, key=None, db=None, config=None)
```

| Argument | Meaning |
| --- | --- |
| `queue` | Nonempty string naming the queue. |
| `payload` | Python value that `json.dumps` encodes as valid JSON. |
| `key` | Optional string label. Repeated keys create separate items. |
| `db` | Database path override for tests. Normal publishing uses configuration. |
| `config` | Configuration path override for tests. An explicit path must exist. |

Publishing uses the current time and returns the integer id after commit, including retention.
Tuple payloads become JSON arrays; integer dictionary keys become strings.
NaN and infinite values fail JSON validation.

| Exception | Cause |
| --- | --- |
| `TypeError` | `json.dumps` cannot encode the payload, for example a set. |
| `ValueError` | Empty queue name, invalid configuration, missing explicit config path, circular payload, or invalid JSON such as NaN. |
| `RuntimeError` | Database or I/O error. |

See [Publish items from Python or a shell script](how-to-publish.md) for complete examples.
