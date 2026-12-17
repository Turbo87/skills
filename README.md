# Skills

Skills for coding agents that support the [Agent Skills](https://agentskills.io) format, such as Claude Code and Codex.

| Skill | Purpose |
| --- | --- |
| [`attach-github-screenshots`](skills/attach-github-screenshots/SKILL.md) | Put screenshots into GitHub PRs, issues, and comments at a consistent size. |
| [`mobile-mode`](skills/mobile-mode/SKILL.md) | Keep replies short and easy to answer while you are on your phone. |
| [`pause-after-commit`](skills/pause-after-commit/SKILL.md) | Pause after each commit with a short summary, so that you can review before work continues. |
| [`write-docs`](skills/write-docs/SKILL.md) | Write or review code comments, doc comments, and docstrings, from one comment up to a whole workspace. |
| [`write-pretty-code`](skills/write-pretty-code/SKILL.md) | Make changed code easier to read and shorter without changing behavior. |

## Installation

Choose one of the two methods. Using both installs each skill twice.

### Any agent

Choose skills interactively with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add Turbo87/skills
```

Install one skill for all your projects:

```sh
npx skills add Turbo87/skills --skill write-docs --global
```

### Claude Code plugin

Install all skills as one plugin:

```sh
claude plugin marketplace add Turbo87/skills
claude plugin install turbo87@turbo87
```

The plugin adds a prefix to each skill name, such as `/turbo87:write-docs`.

## License

[MIT](LICENSE)
