# Changelog

## Unreleased

- **Go is graded.** `go test ./...` was accepted and then INCONCLUSIVE at every
  stop, because nothing read go's report. The verifier now runs
  `go test -json ./...` itself (with `GOENV=off`, `GOFLAGS` empty,
  `GOTOOLCHAIN=local`) and requires every top-level `Test…`/`Fuzz…` function
  in your committed `_test.go` files to pass, by name. New example:
  `examples/go`.
- **Rust repositories are no longer trapped.** With no `.stwin/done-when`, the
  gate detected `cargo test` from `Cargo.toml` and blocked every stop
  INCONCLUSIVE, for a check nothing can grade PASS yet. A detected bar is now
  used only when the verifier can grade it; Rust is "not checked", and says so.
- Known limit, measured and open: a Go package's `init()` can print go's own
  test framing and exit 0 (KNOWN-LIMITS, section 1).

## 0.1.0

First release as a standalone repository, mirrored from
`packages/stwin/plugin` in [Session Twin](https://github.com/sessiontwin/sessiontwin).

- Stop and SubagentStop hook that refuses "done" until the committed bar passes
  on a clean copy of the work, with committed tests restored first.
- Hash-chained receipts in `.stwin/receipts/`.
- Local MCP server: read and propose the bar, run the check now, read receipts.
- Runnable examples for Node and Python.
