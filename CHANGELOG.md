# Changelog

## 0.2.10

Patch release. A connection's idle read timeout now fires no earlier than the configured timeout. The deadline was computed from a clock truncated to whole milliseconds, so it could expire up to 1 ms early (BT-6381). `ConnectionSupervisor` raises "ConnectionSupervisor needs a handler" when its config has no handler class, instead of failing later with a less clear error. The TCP and SSL transports declare the socket returned by `open` as `Port | Tuple`, which the current Beamtalk type checker needs. No API change.
