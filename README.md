# sessiontwin-verify

**Claude Code can't say "done" until your tests pass.**

[![test](https://github.com/sessiontwin/sessiontwin-verify/actions/workflows/test.yml/badge.svg)](https://github.com/sessiontwin/sessiontwin-verify/actions/workflows/test.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-d97757)
![No dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

![Claude tries to stop with the test red, the stop is refused, Claude fixes the code, the receipt says PASS](demo/stwin-demo.gif)

```bash
claude plugin install sessiontwin-verify --marketplace sessiontwin/sessiontwin-verify
```

```bash
mkdir -p .stwin && echo "npm test" > .stwin/done-when
git add .stwin/done-when && git commit -m "stwin: done-when"
```

Start a new Claude Code session in that repository. That's it.
Want to see it first? [Try it in 60 seconds](examples/README.md) on a tiny project with a bug.

## Why

Coding agents stop and say "done" while the tests are red, or without running
them at all. You find out later. Asking the model to "always run the tests" is
a request, not a guarantee: the model that wrote the code is also the one
deciding it works.

sessiontwin-verify moves that decision out of the model and into a check you
committed, run by a separate process.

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

## Works with

Any bar the verifier accepts, for example:

| Stack | `.stwin/done-when` |
|---|---|
| Node | `npm test`, `node --test`, `npx vitest run`, `npx jest` |
| Python | `pytest`, `python3 -m unittest discover` |
| Go | `go test ./...` |
| Several | `npm test && node scripts/check.js` |

With no `.stwin/done-when`, it uses the test command your committed config
declares (`package.json`, `pytest.ini` / `pyproject.toml`, `go.mod`).
Rust is not supported yet: nothing reads `cargo test`'s report, so a Rust
repository is not checked rather than blocked
([KNOWN-LIMITS](KNOWN-LIMITS.md)).
The exact accepted forms are in [plugin/README.md](plugin/README.md#set-the-bar).

## Why not just a Stop hook that runs `npm test`?

You can write one in five lines, and it is better than nothing. Here is what
it does not catch:

| | 5-line Stop hook | sessiontwin-verify |
|---|---|---|
| Refuses the stop when tests are red | ✅ | ✅ |
| Claude deletes or skips the failing test | ❌ passes | ✅ committed tests are restored first; a deleted test plus an empty one is refused ([KNOWN-LIMITS](KNOWN-LIMITS.md)) |
| Claude edits the check itself | ❌ passes | ✅ the bar is read from the commit the session started at |
| Passes only because of ignored local files (build output, your `node_modules`) | ❌ | ✅ runs on a clean copy: tracked and untracked files, `.gitignore` respected, dependencies installed fresh |
| Loops forever on a test Claude cannot fix | ❌ | ✅ stops after 3 refusals and tells you the work is NOT done |
| A record of what was checked | ❌ | ✅ hash-chained receipts in `.stwin/receipts/` |
| "Could not run" reported as pass | often | ✅ INCONCLUSIVE, never PASS |

## FAQ

**Does it slow Claude down?** It runs your check once each time Claude tries to
stop after changing something. A turn that changed nothing runs nothing.

**Does it send my code anywhere?** No. The plugin's own code opens no network
connection. The failing test names go into the Claude conversation like any
other hook output.

**Can Claude get around it?** Claude runs as your user, so a model that
deliberately tampers with the plugin's files can. Those recipes are written out,
with reproductions, in [KNOWN-LIMITS.md](KNOWN-LIMITS.md). Found a new one?
[Open a bypass report](../../issues/new?template=bypass.yml).

**How do I turn it off?** `STWIN_GATE=0` in the environment you start Claude
Code from, or uninstall the plugin.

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

## Next: the office

This plugin is the verifier of [Session Twin](https://github.com/sessiontwin/sessiontwin):
a self-hosted office where you hire AI employees, give them missions on your
repositories, and answer what needs you from one queue. Every mission ends the
same way this plugin ends a turn: done only when its check passes in a process
the employee does not control, with every effect on a hash-chained ledger.

The office runs today from a clone, on Linux, as one person's office on one
machine. ⭐ Star or watch this repository to hear when it is ready for more.

This repository is a mirror of `packages/stwin/plugin` in Session Twin; changes
land upstream first.

## Contributing

`npm test` runs the plugin's suite (Node 22, git): it drives the hook the way
Claude Code does, in throwaway repositories. Bug reports and bypass reports are
the most useful contributions; see the issue templates.

## Licence

Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)).

Claude and Claude Code are trademarks of Anthropic, PBC. This project is not
affiliated with or endorsed by Anthropic.
