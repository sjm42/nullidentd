# Changelog

Notable changes to `nullidentd`, newest first. The layout follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Versions up to 1.1.0 were reconstructed from the git log and the changes
themselves. The repository has no release tags, so each version is dated by the
commit that set it in `Cargo.toml`, and commits made after a version bump are
listed under the next version. The original commit messages are quoted under
each version, except for the routine `cargo update` commits, which only touch
`Cargo.lock`.

## [Unreleased]

## [1.1.2] - 2027-01-01

### Changed

- Updated dependencies.

## [1.1.1] - 2026-12-31

### Added

- This changelog.
- README: a feature list, log levels, and instructions for serving the standard
  ident port 113, with an example systemd unit.
- The Apache License 2.0 as an alternative to the MIT license, in
  `LICENSE-APACHE`. `Cargo.toml` declares the project as `MIT OR Apache-2.0`.

### Changed

- Renamed `LICENSE` to `LICENSE-MIT`.
- The program can be built without git, such as from a source archive. The branch
  and commit are then shown as `unknown` in the `--debug` log.

### Fixed

- The commit shown in the `--debug` log is always the one that was built. It could
  be an older one.

## [1.1.0] - 2026-10-20

### Added

- Controlled shutdown on Ctrl-C (`SIGINT`) and `SIGTERM`: started responses may
  finish within five seconds, and a second signal skips the wait.
- A limit of 64 simultaneous connections across all listeners. Excess
  connections are closed without a response.
- `ERROR : INVALID-PORT` replies to numeric port pairs that are out of range.
- Library: `run`, which runs the daemon with the given options.
- Unit and integration tests.

### Changed

- **Replies no longer have a space before the username**: `UNIX :user` instead of
  `UNIX : user`. The ports are sent back normalized, without extra whitespace or
  leading zeros.
- **Startup fails with a nonzero exit status if any listener cannot be bound.**
  Earlier the failure was logged only with `--debug`, the remaining listeners
  kept running, and the exit status was zero even if there were none.
- **IPv6 listeners are IPv6-only.** `[::]:1113` needs `0.0.0.0:1113` beside it to
  serve IPv4 too.
- Every address that a hostname resolves to is bound, instead of the first one
  that works.
- Requests must end in CRLF and fit in 1024 bytes. Earlier a bare LF was enough
  and the limit was 8 KiB.
- `--timeout` must be 1–3600 seconds, and `--ident` 1–512 printable ASCII bytes.
- Logs go to stderr without color codes, instead of to stdout with them.
- Connection events and client timeouts are logged only with `--debug` or
  `--trace`.
- Library: `OptsCommon::default()` gives the command-line defaults instead of
  empty values.
- Building needs Rust 1.88 or newer.

### Removed

- Logging of request and response contents.
- The `tokio-stream` and `tokio-util` dependencies.

### Fixed

- Temporary accept failures, such as running out of file descriptors, no longer
  stop a listener. They are retried with backoff.

### Security

- Input that is not an ident query is no longer echoed back. The connection is
  closed instead.

Commits: "Heavy refactoring, improve robustness" (0df120e)

## [1.0.6] - 2026-06-12

- Added `AGENTS.md` and development commands in the README. No functional changes.

Commits: "Update docs & deps" (d77042d)

## [1.0.5] - 2026-02-15

- Responses in the debug log are quoted and escaped, so each stays on one line.
- Rewrote the README and added `CLAUDE.md`.

Commits: "Update readme" (29ed752), "oops" (642c280)

## [1.0.4] - 2026-01-02

- Requests and responses are logged with `--debug` (until 1.1.0).
- The timeout log message includes the timeout.
- Library: `clap::Parser` is re-exported.
- Added `rustfmt.toml`.

Commits: "tweaks" (b53e7cf), "tweaks" (eb19255)

## [1.0.3] - 2025-12-15

- The log message for a closed connection no longer includes the listen address.
- Internal cleanup.

Commits: "tweaks" (9d2bb85)

## [1.0.2] - 2025-05-08

- Code formatting only. No functional changes.

Commits: "sigh" (9af27af)

## [1.0.1] - 2025-05-07

- The build script works with `build-data` 0.3, whose calls can fail. No
  functional changes.

Commits: "tunk" (f8f1c27)

## [1.0.0] - 2025-02-21

- Moved to the Rust 2024 edition, which needs Rust 1.85 or newer.
- Documented the options and dual-stack use in the README.

Commits: "Version bump, Rust 2024" (0b96f8a), "Update README.md" (d3e7160)

## [0.0.2] - 2024-11-23

- `--listen` accepts several addresses, for example for dual-stack use.
- Connection log messages include the listen address.
- Requests are no longer logged with `--debug` (until 1.0.4).

Commits: "support dual stack" (d0cdd2e), "Update README.md" (da7f2a8)

## [0.0.1] - 2024-11-23

- First working version: answers every line it receives with a fixed username.
  The options are `--listen`, `--timeout`, `--ident`, `--verbose`, `--debug` and
  `--trace`.

Commits: "Initial version working" (2a72468), "Initial commit" (35a462e)

[Unreleased]: https://github.com/sjm42/nullidentd/compare/d1764f3...master
[1.1.2]: https://github.com/sjm42/nullidentd/compare/e88490c...d1764f3
[1.1.1]: https://github.com/sjm42/nullidentd/compare/0df120e...e88490c
[1.1.0]: https://github.com/sjm42/nullidentd/compare/d77042d...0df120e
[1.0.6]: https://github.com/sjm42/nullidentd/compare/29ed752...d77042d
[1.0.5]: https://github.com/sjm42/nullidentd/compare/b53e7cf...29ed752
[1.0.4]: https://github.com/sjm42/nullidentd/compare/9d2bb85...b53e7cf
[1.0.3]: https://github.com/sjm42/nullidentd/compare/9af27af...9d2bb85
[1.0.2]: https://github.com/sjm42/nullidentd/compare/f8f1c27...9af27af
[1.0.1]: https://github.com/sjm42/nullidentd/compare/0b96f8a...f8f1c27
[1.0.0]: https://github.com/sjm42/nullidentd/compare/d0cdd2e...0b96f8a
[0.0.2]: https://github.com/sjm42/nullidentd/compare/2a72468...d0cdd2e
[0.0.1]: https://github.com/sjm42/nullidentd/commit/2a72468
