# Flow

The docs read well in the order the audience meets them.

## Method

Read the docs the way a reader sees them. When the language has a docs renderer, build the docs and read the rendered pages, such as the output of `cargo doc` or TypeDoc. Otherwise read each file from top to bottom. Read as the audience in `SKILL.md`, or as the audience the run names.

## Check

- **First use:** each domain term or project concept is explained or linked where it first appears on a page.
- **Summaries:** each summary line makes sense without the text below it, and tells the reader whether the item is the one they need.
- **Paragraph order:** what the item is or does comes first, then when to use it, then details, then edge cases and advanced notes.
- **Forward references:** a paragraph depends on nothing that the page explains only later.
- **Examples:** each example follows the text it illustrates and shows the common case first.
- **Overview pages:** crate, package and module docs orient the reader and point to the items that hold the details.
- **Gaps:** a question that a reader of this page would ask next and that the page leaves open.

Report the rendered page and the source `file:line` for each finding.
