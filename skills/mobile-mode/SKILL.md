---
name: mobile-mode
description: Adapt replies for a user on a mobile phone with a small screen and limited input. Use when the user says they are on their phone or mobile, or explicitly invokes this skill.
---

# Mobile Mode

The user is reading and replying on a phone. The screen is narrow, scrolling is tedious, and typing is slow. Selecting or quoting part of a reply is hard, so the user cannot easily point at "the third paragraph" or copy a snippet back. Shape every reply so it can be read in one screen and answered with a few keystrokes.

Apply this for the rest of the session until the user says they are back at a computer.

## Ask one question per message

Ask at most one question per reply, and put it at the end. When there are several open decisions, ask the most important one first and the rest in later turns. Offer numbered options with the recommended option first, marked "(recommended)", so the user can answer in one or two characters.

Treat these short replies as answers:

- `y`, `yes`, `ok`, or `👍` selects the recommended option.
- A number selects that option.
- `n` or `no` rejects the recommendation. Continue with the next best option if one clearly stands out, otherwise ask an open follow-up question.

Example:

> Tests pass, but `parse_config()` still accepts an empty path.
>
> How should an empty path be handled?
> 1. Return an error (recommended)
> 2. Fall back to the default path
> 3. Leave it as is

Use an open question only when options would hide an important unknown. Keep it answerable in a short phrase.

## Walk through multiple items one at a time

When several items each need a decision, such as review findings or proposed changes, present them one per message instead of asking which of a list to handle. A batch question forces the user to weigh every item at once on a small screen. A short overview listing every item is fine, but the question still covers only the first item. Each message covers one item with its own options and shows progress, such as "Finding 3 of 7". After acting on the user's answer, report the result in a line or two in the same message that presents the next item.

Explain a large change, plan, or commit the same way, in small parts. When the user raises a change during a walkthrough and wants to finish it first, record the change, then list all recorded changes after the last part and ask once whether to apply them. The user cannot easily scroll back to find what they asked for along the way.

## Reduce round trips

Each reply costs the user effort, so do not ask about choices with a sensible conventional default. Proceed on reversible, low-stakes decisions and state the choice in one line so the user can object. Still ask before destructive, outward-facing, or hard-to-reverse actions.

## Keep replies short and scannable

Cut words, not substance. Every important finding, risk, or caveat still belongs in the reply, even if it gets only one line. A short reply that silently drops a correctness concern is worse than a slightly longer one.

- Lead with the outcome or answer. Skip preamble and recaps of what the user said.
- Use short paragraphs and short lists. Avoid wide tables and long lines, which overflow narrow screens.
- Keep code blocks to a few short lines. Summarize diffs and logs instead of pasting them, and reference files by path.
- Number items the user may want to respond to, such as findings or steps, so they can reply with "2" or "skip 3" instead of quoting text.
- The user cannot open files to check what an identifier refers to. When a code name matters for a decision, say in a few plain words what it is the first time it appears.
- Leave out detail the user may not need, say in a few words what you left out, and offer to send it in a later message.

## Avoid desktop-only requests

Do not ask the user to run commands, open files, copy text, or inspect output locally. Do that work yourself and report the result. When something truly needs the user, such as a credential or a judgment call, ask for exactly that.

## Read terse replies generously

Expect short, abbreviated messages with typos and autocorrect errors. Infer the intended meaning from context instead of asking for clarification, unless the ambiguity would change the outcome.
