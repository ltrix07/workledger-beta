# WorkLedger beta

**Your AI agent worked for 3 hours. You worked for 20 minutes. How many hours do you bill?**

WorkLedger is a time tracker for freelancers who bill by the hour and work with Claude Code,
Codex or OpenCode (experimental). It reads the session logs those tools already keep on your machine and turns them
into hours per client, project and task.

![Terminal output of wt summary: hours per client, project and task](images/summary.png)

<sub>Real output on made-up data. The breakdown by source (Claude, Codex and so on) is left out to keep it short.</sub>

I built it for my own client work. Now I'm looking for developers to try it, to find out whether
anyone else needs it.

### [Request access](https://github.com/ltrix07/workledger-beta/issues/new?template=access.yml)

**Everyone who asks gets access.** I'm not picking people. The repository is private for one reason:
I want to stay in touch with everyone who uses the tool, so I can ask how it went and get feedback.

The request takes about a minute and you need a GitHub account. I send invites by hand, so it may
not be instant. The invite comes from GitHub, and I reply in your request. After that you can install it yourself or let your agent do it: the repository has
instructions for both.

**You can read the code before you run it.** Testers get the full source: plain Python, no third-party
packages, nothing compiled. `./install.sh --dry-run` prints every change without making any.

## How it counts time

- Agent work counts, even when you are away from the keyboard.
- With Claude Code, if nothing happens for more than 5 minutes, that gap is not billed.
- Two agents on the same task at the same time do not double the hours.
- Background subagents of Claude Code count after the main agent has answered.
- Any task can go on the invoice at $0, for example a fix for your own mistake.
- Hours can be exported to CSV, with your rate and the amount per task.

For example, the reminder task in the picture has two Claude Code turns. The first ran for 71 minutes with an
18-minute gap in the middle, so it counts as 53. The second took 16. Total: 1:09.

With Codex the counting is simpler for now: a turn counts from start to end, pauses included.

## What you need

| | |
|---|---|
| Agent | Claude Code or Codex. OpenCode support is new and experimental |
| System | Linux is tested. macOS should work, but nobody has tried it yet. Native Windows is not supported yet, but it is being worked on. WSL might work, also untested |
| Tools | Python 3.10+, git, a terminal |

It is free and runs on your machine. WorkLedger itself has no account and no telemetry. Hours leave your
machine only if you connect your own [Kimai](https://www.kimai.org/) for invoices. If you
turn on the optional Claude Code hook, the current project and task names are added to your
prompts.

## What I ask for

Use it for a few days of real work and tell me what is annoying, what is missing, and whether
you would trust it with a real invoice. "I don't need this" is a useful answer too.
