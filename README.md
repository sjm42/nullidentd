# nullidentd

A dummy ident (RFC 1413) daemon written in async Rust. It responds to every
ident query with a fixed, configurable username — useful for satisfying servers
that require an ident response without exposing real user information.
It does not look up connection owners, and its replies must not be used for
authentication or access control.

## Features

- Same configurable username in every reply; no real user information
- Any number of listen addresses, IPv4 and IPv6
- Strict request parsing; arbitrary input is never echoed back
- Bounded resource use: connection lifetime, connection count and request size
- Recovers from temporary failures such as running out of file descriptors
- Clean shutdown on Ctrl-C and `SIGTERM`
- Configured entirely with command-line options; no config file, no root needed

## Contents

- [Quick start](#quick-start)
- [Options](#options)
- [Listen addresses](#listen-addresses)
- [Serving port 113](#serving-port-113)
- [Limits](#limits)
- [Protocol handling](#protocol-handling)
- [Logging](#logging)
- [Shutdown](#shutdown)
- [Development](#development)
- [License](#license)

See [CHANGELOG.md](CHANGELOG.md) for what has changed between versions.

## Quick start

Install with a current stable Rust toolchain from a checkout of this repository:

```sh
cargo install --path .
```

Start the daemon on its default address, `localhost:1113`:

```sh
nullidentd --ident nobody --verbose
```

Then send it a query from another terminal:

```console
$ printf '6193,23\r\n' | nc -w1 localhost 1113
6193,23 : USERID : UNIX :nobody
```

To build without installing, use `cargo build --release`, or
`cargo build --profile minsize` for a smaller binary. They are written to
`target/release/` and `target/minsize/`.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `-l`, `--listen <LISTEN>...` | `localhost:1113` | Addresses to listen on, separated by commas |
| `--timeout <TIMEOUT>` | `5` | Maximum connection lifetime in seconds, 1–3600 |
| `--ident <IDENT>` | `user` | Username to reply with, 1–512 printable ASCII bytes |
| `-v`, `--verbose` | off | Log startup, listen addresses and shutdown |
| `-d`, `--debug` | off | Also log connection events and build information |
| `-t`, `--trace` | off | Most detailed logging |
| `-h`, `--help` | | Print help |

## Listen addresses

Give several addresses as a comma-delimited list, for example to serve both IPv6
and IPv4:

```sh
nullidentd --listen '[::]:1113,0.0.0.0:1113'
```

Every address returned when resolving a hostname is bound. IPv6 listeners are
IPv6-only, so the example above also needs its IPv4 listener. All listeners must
bind successfully before serving begins; startup failures and fatal listener
failures produce a nonzero exit status. Use `--verbose` to see the actual bound
addresses, including assigned ports when listening on port 0.

## Serving port 113

Ident clients connect to TCP port 113, while the default is the unprivileged port
1113 on the local host only. To answer real queries, listen on port 113 on a
public address. On Linux this normally needs the `CAP_NET_BIND_SERVICE`
capability, but not root. An example systemd unit:

```ini
[Unit]
Description=Dummy ident daemon
After=network.target

[Service]
ExecStart=/usr/local/bin/nullidentd --listen [::]:113,0.0.0.0:113 --ident nobody
DynamicUser=yes
AmbientCapabilities=CAP_NET_BIND_SERVICE
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Leave out `[::]:113` if the host has IPv6 disabled. Remember to allow the port in
the firewall.

## Limits

The `--timeout` value limits the total connection lifetime. Additional queries do
not extend this deadline.

The daemon handles at most 64 connections across all listeners. Excess
connections are closed without a response. The process file-descriptor limit
must allow additional room for listeners, runtime resources, and pending
accepts. Temporary accept failures, including descriptor exhaustion, are
retried with backoff.

## Protocol handling

A valid query gets the reply `<port-pair> : USERID : UNIX :<ident>`, ending in
CRLF. No extra space is inserted before the username.

Requests must end in CRLF, contain two decimal ports from 1 through 65535,
and fit within 1024 bytes including CRLF. Spaces and tabs around ports and
the comma are accepted. Port fields must contain one through five ASCII digits.
Several queries may be sent on one connection until its lifetime expires.

Recognizable numeric port pairs with invalid ports receive `ERROR : INVALID-PORT`.
Other malformed input, incomplete requests, and oversized requests cause the
connection to close without a response. HTTP probes are not echoed.

## Logging

Logs go to stderr. By default only errors are logged. Routine connection events,
client timeouts, malformed probes, and client I/O failures are logged only with
`--debug` or `--trace`; request and response payloads are not logged. Operational
accept failures are logged at most once per 30 seconds per listener.

## Shutdown

Ctrl-C (`SIGINT`) and, on Unix, `SIGTERM` use the same controlled shutdown:
listeners close, idle connections close, and responses already being written
may finish. Remaining connection tasks are aborted after a five-second grace
period. A second shutdown signal skips the remaining grace period. Fatal
listener failures use the same cleanup path and return a nonzero exit status.

## Development

```sh
cargo build
cargo test
cargo +nightly fmt
cargo clippy --all-targets --all-features
cargo outdated --root-deps-only
```

Format, lint and test before committing. The import settings in `rustfmt.toml`
need nightly rustfmt; stable `cargo fmt` warns about them and applies the rest.
`cargo outdated` checks whether direct dependencies can be updated, and needs
`cargo install cargo-outdated`.

## License

Licensed under either the [MIT license](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.
