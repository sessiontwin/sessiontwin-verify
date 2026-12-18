# Changelog

## 0.1.0

First release as a standalone repository, mirrored from
`packages/stwin/plugin` in [Session Twin](https://github.com/sessiontwin/sessiontwin).

- Stop and SubagentStop hook that refuses "done" until the committed bar passes
  on a clean copy of the work, with committed tests restored first.
- Hash-chained receipts in `.stwin/receipts/`.
- Local MCP server: read and propose the bar, run the check now, read receipts.
- Runnable examples for Node and Python.
