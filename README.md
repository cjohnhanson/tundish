# tundish

A local inbox for coding agents, backed by SQLite. It needs no server or daemon.

tundish is one of the [eng.rip](https://eng.rip/) tools.

## Highlights

- [Publish JSON items](https://tundish.eng.rip/how-to-publish/) from shell scripts and Python into queues, named groups of items.
- [Filter items and format their text](https://tundish.eng.rip/cli-reference/) with jaq, which evaluates jq expressions over JSON.
- [Deliver items into agent sessions](https://tundish.eng.rip/how-to-gaff/) through gaff, a hook runner.
- [Share queued work among agents](https://tundish.eng.rip/cli-reference/#delivery-rules) with leases, temporary claims on items.
- [Keep subscriber progress across sessions](https://tundish.eng.rip/what-is-tundish/#queues-and-subscriptions).
- [Set queue retention limits](https://tundish.eng.rip/cli-reference/#configuration) by item count or age.

## Installation

tundish supports macOS and Linux. Install with one of:

```sh
brew install cjohnhanson/tap/tundish
cargo install --locked tundish
uv tool install tundish
npm install -g tundish
```

Prebuilt binaries are on the [GitHub releases page](https://github.com/cjohnhanson/tundish/releases).

| Package manager | Package | Command |
| --- | --- | --- |
| [pip](https://pip.pypa.io/) | [tundish](https://pypi.org/project/tundish/) | `pip install tundish` |
| [Nix](https://nixos.org/) | [flake](flake.nix) | `nix profile install github:cjohnhanson/tundish` |

### Building from source

tundish needs Rust 1.89 or newer and a C compiler for SQLite. The repository pins a toolchain in `rust-toolchain.toml`.

```sh
git clone https://github.com/cjohnhanson/tundish
cd tundish
cargo build --release
./target/release/tundish --version
```

Put `target/release/tundish` on `PATH`.

## Example

Publish an item with a key, an optional label. A subscription sets delivery rules; a subscriber names the agent receiving items.

```console
$ tundish publish example-reviews --key review:42 '{"text":"Review PR 42"}'
1

$ tundish subscribe example-inbox --as reviewer --queue example-reviews --consume on-ack
created example-inbox
bound reviewer to example-inbox
rules: {"queue":"example-reviews","select":"since_last_read","consume":"on_ack","share":"all","lease":600,"max_attempts":3,"start":"all"}

$ tundish pull example-inbox --as reviewer
tundish: subscription=example-inbox subscriber=reviewer delivered=1 more=0 unacked=0 parked=0 errors=0 dropped=0 lease=0
[example-reviews#1] review:42 {"text":"Review PR 42"}

```

Ack the delivered id to record responsibility; existing items can change it from `1`:

```console
$ tundish ack 1 --as reviewer --subscription example-inbox
acked 1

```

Connect an agent with the [gaff guide](https://tundish.eng.rip/how-to-gaff/).

## Documentation

Start with the [tutorial](https://tundish.eng.rip/getting-started/) or look up commands in the [reference](https://tundish.eng.rip/cli-reference/).
For guides that combine tools, see [eng.rip guides](https://eng.rip/#guides).

List the bundled pages, then read one in your terminal:

```console
$ tundish docs
...

$ tundish docs getting-started
...

```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
