# Full process

You are the lead. You run the setup round, the terminology work, the mechanical checks and the triage. Subagents do the reading, the writing and the validation. "Start a subagent" means whatever your harness offers for a fresh agent with its own context. Track each phase and each work unit in your task tracker.

## 1. Setup round

Before the questions, do the reading that `SKILL.md` asks for, and record a baseline: run the project's checks (see `rust.md` for Rust) and note any failure that exists before you change anything.

Then ask the user once, in one message. Give each question a default. Skip any question that the request already answers.

1. **Process:** quick or full. Recommend full. Ask this only when the user didn't name the process.
2. **Scope:** which paths, public or also private items, tests, examples and benches, and whether prose docs are included. Default: all code in the named crate or package, public and private, without prose docs.
3. **Names:** whether function, type and test names are in scope, or the run is comments only. Default: comments only.
4. **Terminology:** run domain research, use the existing glossary, or neither. Default: the existing glossary when the project has one, otherwise neither.
5. **Rewrite or revise:** *rewrite* derives each comment from the code, and old comments count only as evidence. *Revise* keeps good comments and changes only the ones with findings. Default: rewrite.
6. **Validation:** the maximum number of rounds and which criteria run. Default: 5 rounds, all five criteria.
7. **Order:** whether code changes go before or after the docs. Default: renames first when names are in scope, so that writers document the final names.
8. **Audience:** default the one in `SKILL.md`.

If the user picks quick, run quick write or quick review from `SKILL.md` with these answers.

**Done when** the user has answered and every setting has a value.

## 2. Terminology

Skip this phase when the user chose neither.

- **Existing glossary:** read it in full. It is the reference for every later phase.
- **Research:** build the terminology from the domain's main source. That source is an external specification, a specification file in the repository, the project's own docs, or the code itself. Record each term with its definition, the synonyms to avoid and its source. Start subagents for parts of a large source.
- **Save the result:** add new terms to the existing glossary in its own format. Without a glossary, suggest saving one in the repository, and ask the user where and in which format. One possible entry shape is a term, a definition, the synonyms to avoid and the source. It is an example, not a required format. Commit the glossary changes on their own.

Later runs read the saved glossary instead of researching again.

**Done when** every domain term that the scope uses has one chosen name with a definition, and the glossary change is committed.

## 3. Plan the work units

Split the scope into work units of a few hundred lines each. Keep files that share a concept in one unit. In a workspace, split by crate or package first. In a repository with several languages, give each unit one language, so that each writer follows one set of conventions.

Write a style sheet to your scratchpad that every subagent receives:

- the writing rules from `SKILL.md` and the language reference
- the project's documentation rules
- the glossary, or its path
- a list of which item owns which concept
- the audience
- two short before-and-after examples from this project

**Done when** every file in scope belongs to exactly one unit and the style sheet exists.

## 4. Survey

Start one reader subagent per work unit, in parallel. Readers write nothing. Each one returns:

- facts that the code doesn't settle, each with `file:line`
- names that conflict with the glossary

Merge their returns with the open terminology decisions and ask the user in one batch.

**Done when** the user has answered every question in the batch.

## 5. Renames

Only when names are in scope and the order is renames first. Make the renames from the survey and from the user's answers, run the checks, and commit them on their own, apart from any docs change. For Rust, follow the snapshot note in `rust.md`.

**Done when** the renames are committed and the checks pass.

## 6. Write

Start one writer subagent per work unit, in parallel, each on its own files. Give each writer the style sheet, its file list, the scope, the user's answers, and permission to read any other file but edit only its own. Code stays frozen apart from added doctest examples.

Each writer returns:

- a summary of what it documented
- each fact it could not verify from the code
- each name that conflicts with the glossary
- each fact it kept from an old comment, with the code that confirms it

**Done when** every writer has returned.

## 7. Mechanical checks

Run the checks yourself and send each failure back to the writer that owns the file.

- **Rust:** the checks and the comment-only diff check in `rust.md`.
- **Other languages:** the project's own commands, found in its task runner, `package.json`, CI config or agent instructions. Adapt the comment-only diff check to the language's comment syntax.
- **Every project:** search the changed lines for each avoided term from the glossary.

**Done when** every check passes and the search finds nothing.

## 8. Validate

Start one fresh validator subagent per chosen criterion, in parallel. Give each one the diff, the style sheet, the glossary, `review.md` and its own criterion file. Validators see neither the writers' reports nor your opinion of the work, so that each reading stays independent.

After the first round, run again only the criteria that had confirmed findings, and only on the changed lines.

**Done when** every validator has returned its report.

## 9. Triage and fix

Check each finding against the code yourself. Discard the wrong ones, and record why. Make small fixes yourself and send the rest to the writer that owns the file.

Repeat phases 7 to 9 until a round has no confirmed findings or the round limit is reached.

**Done when** a round has no confirmed findings, or the limit is reached and the remaining findings are listed.

## 10. Hand off

Leave the docs changes in the working tree for review. Report:

- what changed, per work unit
- the check results
- each validation round: confirmed findings, discarded findings with reasons, and open findings
- the questions that came up after the survey
- a numbered list of proposed code changes for the user to approve, such as renames, error message wording, and test names that don't match their assertions

Approved code changes get their own commits, apart from the docs, in the order the user chose.
