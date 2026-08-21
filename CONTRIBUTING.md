# Contributing

Installs Nginx on RedHat/CentOS, Debian/Ubuntu, Archlinux, FreeBSD or OpenBSD servers.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for build/test/lint commands — not repeated here.

## Opening a PR

Use this repo's [PR template](.github/PULL_REQUEST_TEMPLATE.md) — link the ticket (Jira/Linear/an issue) and describe how the change was verified.

## Before you open a PR

- [ ] `molecule test` passes locally for the platform(s) your change affects
- [ ] `molecule lint` (yamllint + ansible-lint) passes
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is built, run, or used
