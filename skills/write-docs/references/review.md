# Review

What every docs review shares, in quick review and in a full-process validator.

## Evidence

Check each claim against the code and the tests, never against the comment itself or another comment. Read the implementation behind each claim and follow the calls it makes. A comment that sounds right is a hypothesis until the code confirms it.

Review the scope you were given. In a diff, review the changed comments and the comments that the changed code made stale.

## Criteria

Each finding belongs to one criterion:

- **Correctness:** a claim disagrees with the code or the tests. [review-correctness.md](review-correctness.md)
- **Terminology:** a term differs from the glossary, or one concept has two names. [review-terminology.md](review-terminology.md)
- **Style:** a comment breaks the writing rules or the project's style. [review-style.md](review-style.md)
- **Flow:** the docs read badly in order, as the audience meets them. [review-flow.md](review-flow.md)
- **Coverage:** docs are missing, misplaced or repeated. [review-coverage.md](review-coverage.md)

## Report

Edit nothing. Report each finding with these fields:

- `file:line` of the comment
- criterion
- problem: what is wrong, and for correctness the code that shows it
- fix: the concrete replacement text, or the text to add
- confidence: high, medium or low

Order the findings by file and line. When a criterion has no findings, say so.
