---
name: attach-github-screenshots
description: Put screenshots into GitHub PR descriptions, issues, and comments with `gh --attach`, a fixed-width layout, and placeholders in prefilled links. Use when a PR, issue, or comment should show screenshots, or when filling screenshot placeholders in a PR the user opened.
---

# Attach GitHub Screenshots

## Choose the flow

Check that `gh pr create --help` lists `--attach`. Older `gh` versions lack it.

Check push access to the base repository with `gh api repos/OWNER/REPO --jq .permissions.push`. Uploads through `--attach` need write access to the base repository, also for a PR from a fork, and fail with GitHub App tokens.

- **Direct:** the agent creates the PR, issue, or comment itself, has push access, and `gh` supports `--attach`. Follow [Upload](#upload).
- **Prefilled link:** the user wants to review the text in a prefilled `issues/new?…` or `compare/…?expand=1` link first. A URL cannot carry files, so use placeholders per [Placeholders](#placeholders), and fill them per [Fill placeholders](#fill-placeholders) once the user says the PR is open.
- **No push access or no `--attach`:** use placeholders and give the user the file paths to upload by hand.

## Capture

Capture at a device scale factor of at least 2, so the images stay sharp on high-density screens. The files keep their full resolution. Only the `<img>` tags limit the displayed size.

## Layout

- Portrait screenshots: `width="350"`, at most two per row.
- Landscape and desktop screenshots: `width="700"`, one per row, which lines up with two portrait columns.
- Put two or more images in Markdown tables, because the cell borders show where one screenshot ends and the next begins. Images in a row share a table with one column each. Stacked images get a one-column table each. Name what each image shows in its column heading, such as the state, "Before", or "After".
- Put a single image on its own, without a table.
- Keep the fixed widths inside tables. Without them, the columns scale the images to the length of their headings.
- Give every image alt text that describes what it shows.

```markdown
| Half height | Peek height |
| --- | --- |
| <img width="350" alt="Sheet at half height" src="…"> | <img width="350" alt="Sheet at peek height" src="…"> |
```

## Upload

`--attach` rewrites only Markdown references to attached files, such as `![alt](./sheet.png)` or `[sheet]: ./sheet.png`. It does not rewrite `<img src="./sheet.png">`, and it appends every attached file that the body does not reference. A fixed width therefore takes two writes:

1. Write the body with `![alt](./file.png)` at each image position and run `gh pr create`, `gh issue create`, `gh pr comment`, or `gh issue comment` with `--body-file` and one `--attach` per file. Paths in a body file resolve relative to its directory. Attach only files that the body references.
2. Read back the body with the uploaded `https://github.com/user-attachments/assets/…` URLs and replace each Markdown image with an `<img>` tag per [Layout](#layout). Write it with `gh pr edit` or `gh issue edit` and `--body-file`, or for a comment with `gh pr comment --edit-last` or `gh issue comment --edit-last`.

Done when the published body shows every image once, at its fixed width, and nothing was appended at the end.

## Placeholders

Lay out the images per [Layout](#layout), with a placeholder at each image position that holds the file name and the alt text:

```markdown
| Half height | Peek height |
| --- | --- |
| <!-- attach file: sheet.png "Sheet at half height" --> | <!-- attach file: peek.png "Sheet at peek height" --> |
```

Keep the files in a stable directory and list their absolute paths in the reply.

## Fill placeholders

The user may have edited the text after opening the PR. Keep every edit: change only the placeholders.

1. Find the PR by its head branch and fetch its body with `gh pr view --json body`.
2. Replace each remaining placeholder with `![alt](./file.png)`, using its alt text. A placeholder the user deleted means that image is unwanted. A placeholder the user moved stays where it is now.
3. Fetch the body again right before writing. GitHub has no conditional write for PR bodies, so start over from step 1 if it changed.
4. Do the first write of [Upload](#upload) with `gh pr edit --body-file`, attaching only the files that are still referenced. Then do the second write with the same fetch and check.

Done when the published body matches the user's text with the placeholders replaced by fixed-width images.
