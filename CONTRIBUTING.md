# Contributing

Thank you for your interest in contributing! Start by
reading the [development conventions]. Submissions that
do not follow the conventions will be rejected.

[development conventions]:
https://github.com/praxis-proxy/conventions/blob/main/docs/conventions.md

## Getting Started

1. Fork the repository and clone your fork.
2. Install the [development tools] and configure Git to sign commits with
   GPG or SSH. The pre-commit hook checks that `commit.gpgsign` is `true`.
3. Run `make setup-hooks` in your clone to install the hook.
4. Build and test with `make build && make test`.
5. Before pushing, run `make all` to build, lint, test and audit Forge.

[development tools]:
https://github.com/praxis-proxy/conventions/blob/main/docs/development.md#requirements

## Picking Up an Issue

Before taking an [open Forge issue], check that it has a milestone and
appears on a project board. [Picking Up Work] requires both. If either is
missing, ask a maintainer to triage the issue first.

Forge's [triage workflow] updates labels only. It can add `triage/accepted`
when a milestone is set, even if the issue is missing a project board.
It does not check or remove assignees.

Use the [priority] field to choose which issue to work on first. Check the
assignees and linked pull requests to avoid duplicating work. If the issue
is available, assign yourself or leave a comment asking a maintainer to
assign you.

[open Forge issue]: https://github.com/praxis-proxy/forge/issues
[Picking Up Work]:
https://github.com/praxis-proxy/conventions/blob/main/docs/development.md#picking-up-work
[priority]:
https://github.com/praxis-proxy/conventions/blob/main/docs/development.md#priority
[triage workflow]: .github/workflows/issue-triage.yaml

## Larger Changes

For larger changes, start with an issue. If maintainers ask for a written
proposal, follow the [proposal process] before implementing the change.

[proposal process]: https://github.com/praxis-proxy/enhancements/blob/main/docs/process.md

## Pull Request Guidelines

Follow the shared [PR conventions] when preparing a pull request.

- At most 750 added lines of production code, excluding tests, docs, examples,
  benchmarks, `Cargo.toml` and `Cargo.lock`
- A `Signed-off-by` trailer on every commit (`git commit -s`)
- Cryptographically signed commits (GPG or SSH)
- Human authorship: commits authored or signed-off by tools are rejected
- Conventional commit subjects (`type(scope): summary`, ≤72 chars)

[PR conventions]:
https://github.com/praxis-proxy/conventions/blob/main/docs/conventions.md#pull-request-conventions
