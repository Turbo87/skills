# Prose docs

For guides, READMEs and other prose documents in any format, such as Markdown files or a how-to written as HTML inside a UI component. The writing rules in `SKILL.md` apply here too.

## One type per page

[Diátaxis](https://diataxis.fr/) names four types of documentation. Decide which one each page is before you write it:

- **Tutorial:** a lesson that takes a newcomer through a complete task, step by step, to a result that works.
- **How-to guide:** the steps to reach one goal, for a reader who already knows the basics.
- **Reference:** neutral, complete facts to look up, such as options, commands or formats.
- **Explanation:** background and reasons, such as the design of a system and the tradeoffs behind it.

Keep each page to one type. When a page mixes types, split it, or move the other parts to a page of their type and link to it. Generated API docs are reference already, so a prose page links to them instead of repeating them.

## Checks

The checks depend on the file format:

- **Links:** every relative link and anchor resolves. Check external links when the project's tooling does.
- **Build and lint:** run the project's build or lint for that file type, such as a Markdown linter, a docs site build or the type checker of a UI framework.
- **Code samples:** each sample runs or compiles with the versions the project uses.
- **Commands:** each command in a guide works when a reader copies it.
