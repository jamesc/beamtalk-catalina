# Changelog

## Unreleased

- The parts of the server that nobody outside needs are now `internal`: `Acceptor`, `AcceptorPoolSupervisor`, `Connection` and `ShutdownListener`. The compiler refuses their names in another package (E0401). None of them was in the README's public API. The next release therefore needs a new series, 0.3.0 (BT-7390).
- Windows isn't supported any more: Beamtalk isn't built for it after 0.11.2, and Catalina isn't tested there (BT-7532).

## 0.2.12

Patch release. Declared types only, no change in behaviour.

- `Socket shutdown:` and a transport's `shutdown:how:` take `#read | #write | #read_write`, the three values they always documented, instead of any `Symbol`. If your code passes a value typed `Symbol`, or your own transport takes one and hands it on to `TCPTransport` or `SSLTransport`, declare it with the same type; the compiler reports the place (BT-7150).
- The file handle inside `SSLTransport` is declared as `IoDevice | Pid`, which the next Beamtalk type checker needs (BT-7150).

## 0.2.11

Patch release. It needs Beamtalk 0.10.0 or later (`min-beamtalk`); 0.9.0 is not supported. Until 0.10.0 is released, use a `nightly` or `edge` build.

A start that fails because the listen sockets cannot open now raises `ListenerError`, an `Error` whose `reason` is the transport's (`#eaddrinuse`, `#eaddrnotavail`, `#eacces`, ...). Before, the reason was only in the text, which is unchanged. A failed start's own error has the `ListenerError` as its `reason` on edge builds and from the first nightly after 2026-12-22. The acceptor's "Unexpected error in accept" error now has the accept error as its `reason` too (BT-7017).

## 0.2.10

Patch release. A connection's idle read timeout now fires no earlier than the configured timeout. The deadline was computed from a clock truncated to whole milliseconds, so it could expire up to 1 ms early (BT-6381). `ConnectionSupervisor` raises "ConnectionSupervisor needs a handler" when its config has no handler class, instead of failing later with a less clear error. The TCP and SSL transports declare the socket returned by `open` as `Port | Tuple`, which the current Beamtalk type checker needs. No API change.
