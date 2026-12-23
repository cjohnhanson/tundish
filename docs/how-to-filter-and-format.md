<!-- metadata
title: "How to filter items and format their text"
description: "Select CI failures, format their text, and diagnose missing items"
type: guide
-->

# How to filter items and format their text

Select failed CI results on `main` and print their result URLs.
You need [tundish](getting-started.md#installation) and payloads with `status`, `branch`, and `url` fields.

## Set the filter and template

A subscription sets delivery rules for a queue, a named group of items.
Subscriber `maintainer` keeps its [position](what-is-tundish.md#queues-and-subscriptions) across pulls. A pull prints items and records delivery.

With `--queue`, omitted rules reset to defaults. Include every rule you need to keep.
Use a new name if `failures` serves another task.

```console
$ tundish subscribe failures --as maintainer --queue ci --filter '.payload.status? == "failed" and .payload.branch? == "main"' --template '"\(.payload.branch) failed: \(.payload.url)"'
created failures
bound maintainer to failures
...

$ tundish check
ok

```

The jaq filter selects items; the template formats text. Both use jq expressions over the item JSON.
`.payload` accesses the published value; `?` skips inaccessible fields.

## Check selection and text

Publish representative payloads, then pull.
```console
$ tundish publish ci '{"status":"failed","branch":"main","url":"https://ci.example.com/7"}'
1

$ tundish publish ci '{"status":"passed","branch":"main","url":"https://ci.example.com/8"}'
2

$ tundish publish ci '{"status":"failed","branch":"feature","url":"https://ci.example.com/9"}'
3

$ tundish publish ci '"not an object"'
4

$ tundish pull failures --as maintainer
tundish: subscription=failures subscriber=maintainer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=0 lease=0
main failed: https://ci.example.com/7

```

## Find why an item did not arrive

Inspect the fourth publication's returned id; existing items can change it from `4`:

```console
$ tundish show 4
{
  "id": 4,
  "queue": "ci",
  "key": null,
  "payload": "not an object",
  "created_at": 1767225600
}

```

This item does not match: `?` skips its inaccessible fields without a filter error.
Compare the payload with the filter's conditions.

Check `last_error` for filter errors. A pull reports `errors` and resets it; status then shows zero but keeps `last_error`.

```console
$ tundish status
...

```

Without `--queue`, this command prints the stored rules and changes nothing for the bound subscriber:

```console
$ tundish subscribe failures --as maintainer
...

```

Changing a filter does not revisit earlier items. After correcting rules, publish and pull a fresh item.
If `dropped` is nonzero, check [retention loss](how-to-retention.md#check-for-retention-loss).
See [Subscription rules](cli-reference.md#filters-and-templates) for syntax and template errors.
