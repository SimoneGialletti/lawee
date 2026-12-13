# Agent guide

Lawee is a static guided demo: plain JS, CSS and HTML, no framework and no dependencies. The README (in Italian) explains the story, the files and the step format: read it before changing anything.

## How we work

- One issue, one branch, one PR. Only start from issues labelled `ready-for-agent` with written acceptance criteria.
- If the issue is labelled `needs-plan`, write the plan in a comment and wait for approval before touching code.
- A file has one agent at a time. If an open PR already touches a file you need, stop and say so in the issue.
- Small PRs: do what the issue asks and nothing else. Anything else you notice becomes a new issue.
- Issues, commits, PRs and code comments are in English. The demo copy (what the viewer reads) stays in Italian.

## Checks before opening the PR

1. `python3 lawee/build.py` must finish without errors.
2. `public/lawee-umhudb/index.html` is generated: never edit it by hand; rebuild it and commit it together with the sources.
3. Open the page with `?fast` and watch all 14 steps, at 360 px and on desktop, with no console errors.
4. Re-read the diff with fresh context (three rounds at most) and state in the PR what you verified and what you did not.

## Sensitive paths

PRs touching these paths are not merged without Simone's approval. Label them `sensitive-path`.

- Deploy and privacy: `wrangler.jsonc`, `public/_headers`, `public/robots.txt`, `public/index.html`, `lawee/build.py`.
- CI and agent permissions: `.github/`, `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.agents/`, `.codex/`.
- Licences: `lawee/media/`, `lawee/src/sprite.svg`.
- Copy the client reads: `lawee/src/story.js`.

## Do not

- Do not deploy: Simone decides when to release.
- Do not merge PRs, change repository settings or add secrets.
- Do not change the address slug, the `noindex` rules, the contacts or the cited laws unless an issue asks for it explicitly.
- Do not add dependencies or frameworks.

## Review guidelines

Reviewers leave comments and do not write code. Flag above all: demo steps that break, sources and generated file out of sync, regressions at 360 px, undeclared changes to sensitive paths, copy or cited laws changed without the issue asking for it.
