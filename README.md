# WorkLedger beta

**Your AI agent worked for 3 hours. You worked for 20 minutes. How many hours do you bill?**

WorkLedger is a time tracker for freelancers who bill by the hour and work with Claude Code,
Codex or OpenCode (experimental). It reads the session logs those tools already keep on your machine and turns them
into hours per client, project and task.

I built it for my own client work. Now I'm looking for 10–15 developers to find out whether
anyone else needs it.

### [Request access](https://github.com/ltrix07/workledger-beta/issues/new?template=access.yml)

It takes about a minute. The code is in a private repository, and I send invites by hand.

## How it counts time

- Agent work counts, even when you are away from the keyboard.
- With Claude Code, if nothing happens for more than 5 minutes, that gap is not billed.
- Two agents on the same task at the same time do not double the hours.
- Background subagents of Claude Code count after the main agent has answered.
- Any task can go on the invoice at $0, for example a fix for your own mistake.

With Codex the counting is simpler for now: a turn counts from start to end, pauses included.

## What you need

| | |
|---|---|
| Agent | Claude Code or Codex. OpenCode support is new and experimental |
| System | Linux is tested. macOS should work, but nobody has tried it yet. Windows is not supported natively. It might work through WSL, also untested |
| Tools | Python 3.10+, git, a terminal |

It is free and runs on your machine. There is no account and no telemetry. Hours leave your
machine only if you connect your own [Kimai](https://www.kimai.org/) for invoices. If you
turn on the optional Claude Code hook, the current project and task names are added to your
prompts.

## What I ask for

Use it for a few days of real work and tell me what is annoying, what is missing, and whether
you would trust it with a real invoice. "I don't need this" is a useful answer too.
