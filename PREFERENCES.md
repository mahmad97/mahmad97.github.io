# Preferences

How the owner of this repo wants AI agents to work. `AGENTS.md` covers the codebase itself.

## Commits

- One-line [Conventional Commits](https://www.conventionalcommits.org/) messages, e.g. `fix: correct canonical URL on 404 page`.
- No `Co-Authored-By` or any other attribution trailer naming an AI tool. If one slips into an unpushed commit, amend it out.
- Commit or push only when asked.

## Writing

- No emojis in site copy, READMEs, docs or commit messages, even where a template uses them.
- `AGENTS.md` and this file describe how things are _now_. State the rule or current shape, then stop: no "this used to be X", no rationale for past fixes. Keep constraints that prevent a real failure. Finished work goes in the `## Done` section of `TODO.md`; git records what changed.

## Review judgement

This is a personal site, so taste beats generic style convention. Report accessibility and correctness problems (contrast, tab order, broken behaviour) as real issues. For pure style or consistency conventions, suggest once and drop it if the owner likes it as is. Those calls are recorded under `## Settled` in `TODO.md`; check there before filing a style issue.
