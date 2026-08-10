# Memory & Continuity (Lite)

Plain-text memory for Claude Code. Two skills that create three markdown files
your agent writes and reads, so a fresh session already knows the project.

No database, no server, no network calls. Three files you can read yourself.

## The problem it addresses

Every new session starts empty. You re-explain the project, re-state the
constraints you already agreed, and re-discover the thing that broke last week.
Claude Code's `CLAUDE.md` covers what the project *is*. It does not carry what
happened, what was decided, or where you stopped.

## Install

**Claude Code** (verified):

```
/plugin marketplace add clearstackhq/clearstack-lite
/plugin install memory-continuity-lite@clearstack
```

**Any other agent with a skills directory** (written for, not verified):

```
npx skills add clearstackhq/clearstack-lite
```

Then, once per project:

```
/memory-init
```

`memory-init` writes its boot block to the instruction file your agent actually
reads, using `AGENTS.md` or `CLAUDE.md` depending on what the project already
has. It tells you which one it chose.

## What it creates

Three files under `memory/`, plus a boot block appended to your `CLAUDE.md`.

| File | Job |
|---|---|
| `PROJECT.md` | What the project is right now. Edited in place, stays under one screen |
| `DECISIONS.md` | Settled choices and why. Append only |
| `SESSIONS.md` | What happened and when. Append only |

`memory-init` reads your repo before writing any of it: the README, the build
and test config, the entry point, the layout. It runs your test command and
records whether it passed. Every claim in `PROJECT.md` comes from a file it read
or a command it ran.

`checkpoint` records what a future session would otherwise have to rediscover. It
applies one test to every candidate line: would a future session waste time, or
repeat a mistake, without this? Anything that fails is dropped rather than
shortened.

## Check it yourself, in one session

Install it, run `/memory-init`, do a normal session's work, then run
`/checkpoint`. Open a **fresh** session and ask:

> What is this project, how do I run the tests, and what should I do next?

If it cannot answer from the files alone, you have lost ten minutes and you
found that out immediately rather than after a month.

## What it does not do

- It does not make the model smarter and it does not write your code.
- It is not a vector database and it is not agent orchestration. It is two
  skills and three markdown files.
- On a large codebase `PROJECT.md` grows past one screen, which is the exact
  problem it exists to prevent. Trimming it is manual in this pack.
- Session start-up is manual here. The boot block tells the session to read the
  files; nothing automates that for you.
- **It is tested on Claude Code and nowhere else.** The skills are written to
  work with any agent that reads a skills directory, and the memory files
  themselves are plain markdown with nothing agent-specific in them. But
  "written to work" is not "verified to work", and only Claude Code has been
  verified. If you run it elsewhere and something is wrong, tell us and it gets
  fixed.

## The full stack

This free pack is two of six skills. It is not time limited and not crippled:
both skills do the whole job they describe.

The paid pack adds the four that automate what this one leaves to you:

- `catchup` cold-boots a session from your memory files
- `safe-compact` saves state before your context gets compacted
- `decide` locks a decision together with its reasoning
- `prune` removes stale claims, with your approval

Nine files, about 14 KB, all plain markdown you can read before running
anything. EUR 29, one time, at <https://getclearstack.carrd.co>

## Repository layout

The two skills appear twice in this repository, on purpose:

```
skills/<name>/SKILL.md                              for the skills CLI
plugins/memory-continuity-lite/skills/<name>/SKILL.md   for Claude Code plugins
```

Claude Code installs plugins from `.claude-plugin/marketplace.json`, which points
at `plugins/memory-continuity-lite`. The `npx skills` CLI looks for a top-level
`skills/` directory instead and does not search `plugins/`. Supporting both
means carrying both paths.

**The two copies must stay identical.** If you change a skill, change it in both
places in the same commit.

## Privacy

This plugin makes no network calls, collects no telemetry, and sends nothing
anywhere. It has no account, no analytics, and nothing to opt out of.

What it touches, and nothing else:

- **Reads** files already in your project, so it can describe them accurately
- **Writes** three markdown files under `memory/`, and appends one block to your
  `CLAUDE.md`
- **Backs up** any file it is about to modify to `<filename>.bak` first

All of it is plain text you can read before and after running it. You can verify
every claim above by reading the two `SKILL.md` files, which are the entire
plugin. There is nothing else in it.

## Licence

MIT. See [LICENSE](LICENSE). Use it, change it, ship it.

The paid pack is licensed separately and more restrictively.

## Not affiliated with Anthropic

Clearstack is an independent product. It is not affiliated with, endorsed by, or
sponsored by Anthropic. Claude and Claude Code are trademarks of Anthropic.

Support: clearstack.support@gmail.com
