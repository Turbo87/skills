---
name: write-docs
description: Write or review code comments, doc comments, and docstrings in any language, from one comment up to a whole workspace. Also covers guides and other prose docs when the user asks for them.
---

# Write Docs

Documentation here means doc comments, docstrings and regular code comments. A README counts too when it is the crate or package docs, for example through `#![doc = include_str!("../README.md")]`. Guides and other prose documents in any format count only when the user puts them in scope. Then also read [references/prose-docs.md](references/prose-docs.md).

## Read the project first

Before you plan or write anything, read the project's own rules: `AGENTS.md`, `CLAUDE.md`, contributing and coding-standards docs, and any file they point to. Find the project's glossary or terminology document, whatever its name, location or format. The project's instructions often point to it. Where any of these differ from the rules below, the project's rules win.

## Choose the run

Each run has three settings.

- **Action:** *write* edits files. *Review* reports findings and edits nothing.
- **Scope:** a single comment, an item, a file, a module, a crate or package, or the whole workspace. Infer it from the request. Ask only when the request leaves it unclear.
- **Process:** *quick* works inline with no subagents. *Full* is the multi-phase process with writer and validator subagents in [references/full-process.md](references/full-process.md).

Pick the process:

- When you loaded this skill on your own, run quick.
- When the user started the run at crate, package or workspace scope, read [references/full-process.md](references/full-process.md) and run its setup round. It asks whether to run quick or full and recommends full.
- At smaller scopes, run quick unless the user asks for full.

For Rust, also read [references/rust.md](references/rust.md). For other languages, express the rules below in the doc format the project already uses, such as TSDoc `@throws` or the sections of a Python docstring.

## Quick write

1. Read the code you document, the code it calls, and its tests. Old comments are evidence. Keep a fact from an old comment only when the code confirms it.
2. Write each comment from what the code does, following the rules below.
3. Run the project's checks for the files you touched: docs build, doctests, linters and formatter. Find the commands in the project's instructions, task runner or CI config.
4. Reread each changed comment against the code.

Done when every in-scope item has docs that follow the rules, the checks pass, and every open question is with the user.

## Quick review

Read [references/review.md](references/review.md) and all five criterion files it lists. Apply every criterion to the scope and report the findings in the format that `review.md` gives.

Done when every comment in scope was checked against every criterion.

## Writing rules

These apply in every mode.

- **Plain language.** Write short sentences in active voice with common words. Use no idioms and no Latin abbreviations such as "e.g." or "i.e.".
- **Audience.** Write for a junior developer who knows the basics of the language and of the domain, but not the details of its specifications or this codebase. The user can name another audience.
- **One name per concept.** Use the glossary's term and never its avoided synonyms. Define each term once, at the item that owns the concept, and link to that definition from everywhere else.
- **Code formatting.** Put identifiers and literal codes in backticks, unless the format has a better built-in option such as a link to the item.
- **Summary line.** Start each item's docs with a summary line that makes sense on its own, because tools show it alone in lists and search results.
- **Failure modes.** Document every way an item can fail and what causes each one: errors, exceptions, rejected promises, panics.
- **Examples.** Decide per item whether an example earns its place. Weigh how large and complex the item is, how long the example would be, and whether another place that readers can find already shows the same use. In that last case, link to it. Handle errors in examples the way real code should, and make examples compile or run.
- **Units and reference frames.** State them wherever a value has them, such as milliseconds, bytes, UTC, or whether an index counts from 0 or 1.
- **Reasons.** Explain why a rule exists when the reason isn't obvious, such as a requirement of a specification or real input that breaks it.
- **Current behavior.** Comments describe current behavior, durable intent and constraints. Each comment adds what the code can't say.
- **Questions.** Turn a claim that the code doesn't settle into a question for the user. Leave the claim out until the user answers.
