---
name: checkpoint
description: Record what a future session must know into this project's memory files. Use when work reaches a durable outcome such as a fix, a discovered constraint or a paused task, or when the user asks to save state.
---

A checkpoint is small. It captures what would otherwise have to be rediscovered, and nothing else.

Needs `memory/`. Run `memory-init` if it is missing.

## What earns a line

One test, applied to every candidate: **would a future session waste time, or repeat a mistake, without this?**

Earns a line:

- A constraint found the hard way, and what it costs to break it.
- A fix, recorded by its cause rather than its symptom.
- Something that turned out to be deliberate and must not be "fixed".
- Where work stopped, and the one concrete next action.

Fails the test:

- Anything the code, the tests or the commit history already state.
- Narration of what was tried.
- Detail that only matters inside this conversation.

A candidate that fails is dropped, not shortened.

## Routing

| The thing | Goes to | How |
|---|---|---|
| Changes what the project is, or how to run it | `PROJECT.md` | Edit in place, and delete the line it replaces |
| What happened this session | `SESSIONS.md` | Append at top |
| A settled choice with a rejected alternative | `DECISIONS.md` | Not yours to write. Say so, and tell the user to record it themselves |

Locking a decision is the user's act, not yours. Recording that one was made is fine; writing it into `DECISIONS.md` on your own initiative is not.

`PROJECT.md` earns its keep by staying short. Replacing a stale line there is the point, not a side effect.

Deleting memory is approval-gated, and this skill does not route around that gate. A removal you can pair with the line that replaced it is a replacement, and it is yours to make. Everything else stays where it is and goes into your report for the user to decide on.

## Steps

1. **Get the real date.** Read the system date before writing it anywhere. A conversation can stay open past midnight.
   Done when today's date came from the system rather than from memory.

2. **List the candidates.** Everything from this session that might earn a line, written out.
   Done when every item on the list has visibly passed or failed the test above.

3. **Route and write.** Place each survivor per the table, one or two sentences each.
   Done when every survivor sits in exactly one file.

4. **Replace, do not sweep.** Delete only a line that the content you just wrote directly replaces: same subject, now superseded by something specific you added in this pass. Anything else that looks stale, duplicated or wrong stays where it is and goes into your report instead, for the user to approve.
   Done when every deletion you made can be paired with the exact line that replaced it, and everything else you noticed is in the report rather than removed.

5. **Report.** Name the files changed, quote the lines added, pair each deletion with its replacement, and list what you left untouched for review.
   Done when the user can see exactly what was recorded and exactly what was removed without opening a file.

## Entry shape

`SESSIONS.md`, newest at top:

```
## 2026-07-30
Done: what is now true, and how it was verified
Open: what is unfinished
Next: the one concrete next action
```

`Done` without the verification is a claim, not a record. Where something was not verified, say that instead.

## A note on what this pack does not include

This is the free two-skill pack. Two jobs are left to you here: locking a
decision into `DECISIONS.md`, and clearing out stale lines. Both are deliberate
acts that this skill will not perform on its own initiative.

The full stack adds skills that handle both with your approval, plus cold-boot
and compaction safety. Details at https://getclearstack.carrd.co
