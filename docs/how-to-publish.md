<!-- metadata
title: "How to publish items from Python or a shell script"
description: "Publish JSON, handle publishing errors, and check the stored item"
type: guide
-->

# How to publish items from Python or a shell script

Publish JSON into a queue, a named group of items.
You need [tundish](getting-started.md#installation); Python examples also need CPython 3.10 or later.

## Choose the queue and payload

Run your publisher and reader as the same user on the same machine.
Both use `~/.config/tundish/config.yml`; the default database is `~/.local/state/tundish/tundish.db`.

Choose a queue per source. Keep payload fields and types consistent.
An optional key labels an item. Repeated keys add items without replacing earlier ones.

## Publish from Python

Install the package in your Python environment:

```sh
pip install tundish
```

Save this program as `publish.py`:

```python
import sys

import tundish

try:
    item_id = tundish.publish(
        "ci",
        {"status": "failed", "branch": "main"},
        key="build",
    )
except (TypeError, ValueError) as error:
    print(f"Check the payload and configuration: {error}", file=sys.stderr)
    sys.exit(1)
except RuntimeError as error:
    print(f"Publish failed: {error}", file=sys.stderr)
    sys.exit(1)
else:
    print(item_id)
```

Run it:

```sh
python3 publish.py
```

The printed integer identifies the committed item.
To inspect it, run `tundish show <id>` with that integer and compare `payload` with your input.

## Publish from a shell script

Add `set -e` before this command in a `sh` build script.
A failed publish then ends the script with the command's exit status.
On success, it prints the id and exits 0.
Omit the JSON argument to read standard input.

```console
$ tundish publish ci --key build '{"status":"failed","branch":"main"}'
1

```

## Handle a failed publish

For Python, correct the exception's cause before retrying:

| Exception | Cause |
| --- | --- |
| `TypeError` | The payload contains a value that `json.dumps` cannot encode, such as a set. |
| `ValueError` | The queue name is empty, configuration is invalid, or the payload cannot become valid JSON. |
| `RuntimeError` | A database or I/O operation fails. |

NaN and circular values raise `ValueError`.
See [Python publishing](cli-reference.md#python-publishing) for the argument contract.

For `tundish publish`, invalid JSON exits 1 and stores nothing.
Invalid configuration exits 2; correct the reported file and setting.
Database and I/O errors exit 1. Read the error on standard error before retrying.
See [exit codes](cli-reference.md#tundish).

## Check the stored item

Inspect the returned id; existing items, including the Python example, can change it from `1`:

```console
$ tundish show 1
{
  "id": 1,
  "queue": "ci",
  "key": "build",
  "payload": {
    "status": "failed",
    "branch": "main"
  },
  "created_at": 1767225600
}

```

For a continuous publisher, [receive Slack messages](how-to-slack.md).
