# sessiontwin-verify

**Claude Code can't say "done" until your tests pass.**

![Claude tries to stop with the test red, the stop is refused, Claude fixes the code, the receipt says PASS](demo/stwin-demo.gif)

```bash
claude plugin install sessiontwin-verify --marketplace sessiontwin/sessiontwin-verify
```

```bash
mkdir -p .stwin && echo "npm test" > .stwin/done-when
git add .stwin/done-when && git commit -m "stwin: done-when"
```

Start a new Claude Code session in that repository. That's it.

## What it does

Every time Claude tries to end a turn, a Stop hook runs **your committed check**:

- **On a clean copy of the work**, with your committed test files put back first.
  Deleting, skipping or editing the failing test does not make it pass.
- **From the bar in the commit the session started at.** Claude editing
  `.stwin/done-when` mid-session changes nothing.
- **Red means the stop is refused.** Claude is told which tests fail and sent
  back to work. After 3 refusals it may stop, and you are told plainly that the
  work is **NOT done**.
- **Every verdict leaves a receipt** in `.stwin/receipts/`: a hash-chained line
  naming the bar, the commit, the verdict and the failing tests.

```text
stwin: blocked stop 1 of 3 — FAIL: adds two numbers      <- Claude tried to stop with the test red
                                                            Claude fixes add.js
stwin receipt #3: PASS                                    <- the next stop runs the check again
```

No dependencies to install, no account, no server. A local MCP server also lets
Claude read the bar, propose one (you commit it), run the check now, and read
receipts.

## Before you install

- **It runs the repository's committed check, with no permission prompt, at the
  end of every turn.** Enable it only in repositories you trust.
- Graded commands run without network on Linux. Linux is measured; macOS is not
  yet; Windows is not supported.
- Receipts are local and unsigned: tamper-evident, not tamper-proof.
- It is a gate, not a security boundary. The known ways around it, with
  reproductions, are in [KNOWN-LIMITS.md](KNOWN-LIMITS.md).

Full details (accepted bar forms, every verdict, settings, MCP tools):
[plugin/README.md](plugin/README.md).

## Part of Session Twin

This plugin is the verifier of [Session Twin](https://github.com/sessiontwin/sessiontwin),
a self-hosted office of AI employees where a mission is done only when its
check passes in a process the employee does not control. This repository is a
mirror of `packages/stwin/plugin` there; changes land upstream first.

## Licence

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).

Claude and Claude Code are trademarks of Anthropic, PBC. This project is not
affiliated with or endorsed by Anthropic.
