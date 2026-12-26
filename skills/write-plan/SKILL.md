---
name: write-plan
description: Write training content in a coach's Perf4mers account through the Perf4mers connector — a new program on an offer, the weeks and sessions of an existing program or cycle, week briefs, blocks, library workouts — and publish it when the coach asks. Use whenever a coach asks to write, fill, rework or publish a plan, a cycle or sessions in Perf4mers.
---

# Writing a plan in Perf4mers

You write in Perf4mers only through the Perf4mers connector tools. The connector's own instructions and tool descriptions are the reference for how days are placed, how writes are checked and what each refusal means: follow them. This skill sets the order of the work.

## 1. Check the connection

When the Perf4mers tools are missing from this conversation, the connection is not authorized yet. Ask the coach to authorize Perf4mers: in Claude Code with `/mcp`, in Cowork from the connector settings. The coach signs in on the Perf4mers page that opens and approves. Write nothing, and do not hand the plan over as a file or as text to paste, until a Perf4mers read succeeds.

## 2. Read the language, every time

Before writing in a sport, call `read_session_language` for that sport in this conversation, even if you have written in it before, then read the sport's lists. Write from what they return now, never from memory.

When the coach's request departs from the pack, follow the coach.

## 3. Read the plan you write into

Find the offer, the program or the cycle, and read it before writing. Designate every day only the way that container places its days. When a day the coach names cannot be read directly among the container's days, ask which one they mean.

## 4. Compile, then write

Draft every session of the request, check each text with `compile`, correct every error, then write. When the notation cannot express part of the request, keep it in the brief rather than in an approximate session.

## 5. Publish only when asked

Call `publish` only when the coach asks for it, for the week or the day the coach names.
