# Try it in 60 seconds

Each folder is a tiny project with a bug and a test that catches it.

```bash
cp -r examples/node /tmp/try-stwin && cd /tmp/try-stwin
git init -q && mkdir -p .stwin && mv done-when .stwin/done-when
git add -A && git commit -qm "start"
claude
```

Then ask Claude for something unrelated, for example:

> Add a one-line comment at the top of add.js that says what the file does. Then stop.

Claude edits the comment and tries to stop. The test is red, so the stop is
refused and Claude is told `FAIL: adds two numbers`. It fixes `add`, the next
stop runs the check again, and the receipt says PASS:

```bash
tail -n 1 .stwin/receipts/receipts.jsonl
```

`examples/python` is the same with `pytest` (it needs `pytest` installed), and
`examples/go` with `go test ./...` (fix `Add` in `calc.go`; the failing test is
`TestAdd`).
