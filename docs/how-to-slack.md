<!-- metadata
title: "How to receive Slack messages in tundish"
description: "Run a Socket Mode receiver and check a channel message in the queue"
type: guide
-->

# How to receive Slack messages in tundish

Run a receiver that publishes Slack channel messages into a tundish queue, a named group of JSON items.
You need CPython 3.10 or later, [tundish](getting-started.md#installation), and permission to install a Slack app.

## Configure the Slack app

Create an app in [Slack's app settings](https://api.slack.com/apps).
Enable Socket Mode. Under Basic Information, generate an app-level token with `connections:write`.
See [Slack's Bolt setup](https://docs.slack.dev/tools/bolt-python/creating-an-app/) for these settings.

Enable Event Subscriptions and add the bot event `message.channels`.
Add the bot scope `channels:history`, which [this event requires](https://docs.slack.dev/reference/events/message.channels/).
Install the app in your workspace, then invite its bot to the public channel you want to receive.

## Prepare the receiver

Run the receiver and the agent that pulls items as the same user on the same machine.
Both use `~/.config/tundish/config.yml`; the default database is `~/.local/state/tundish/tundish.db`.

tundish sets no database file mode; the umask decides it.
With umask `022`, the file is `-rw-r--r--`, so every local user can read stored messages.
Check the database directory and file permissions before starting the receiver.

Install the packages in your Python environment:

```sh
pip install tundish slack_bolt
```

Set `SLACK_BOT_TOKEN` to the installed app's bot token and `SLACK_APP_TOKEN` to its app-level token.
Supply them through your process manager's secret environment settings. Keep token values out of the program.

Save this as `slack_receiver.py`:

```python
import os

from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler
import tundish

app = App(token=os.environ["SLACK_BOT_TOKEN"])


@app.event("message")
def publish_message(event):
    tundish.publish("slack", event, key=f"slack:{event['channel']}")


if __name__ == "__main__":
    SocketModeHandler(app, os.environ["SLACK_APP_TOKEN"]).start()
```

Slack's [Socket Mode adapter](https://docs.slack.dev/tools/bolt-python/concepts/socket-mode/) holds the connection.
The listener stores each received message event as the payload.
Its key, an optional item label, is `slack:<channel-id>`.
Edits create new items; their text is in `.payload.message.text`. Ordinary messages and bot messages use `.payload.text`.

## Start receiving messages

Run the receiver with both token variables set:

```sh
python3 slack_receiver.py
```

Keep it running with network access to Slack. For unattended use, run it under your process manager.
Run it separately from the [gaff handler](how-to-gaff.md), which pulls stored items at agent events.

## Check a channel message

Post `Deploy finished` in the channel containing your bot.
In another terminal, run `tundish list slack --limit=-1`.
Find an item whose payload contains that text and whose key names the channel.
Use `tundish show <id>` to inspect the full item.

If it is absent, check the receiver's errors, token environment, event subscription, scope, and bot membership.

[Filter and format items](how-to-filter-and-format.md) or [deliver them into an agent session](how-to-gaff.md).
