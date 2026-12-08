# m31a-verification-discipline

An M31A extension packaging the `verification-before-completion` skill from [Jesse Vincent's superpowers repository](https://github.com/obra/superpowers): an evidence-first gate enforcing fresh verification command output before claiming tests pass, builds succeed, or tasks are complete.

## What This Extension Provides

- **1 Agent Skill** under `skills/`:
  - `verification-before-completion` — Requires identifying the exact verification command, executing it fresh, reading full output and exit codes, and citing observed evidence before making any completion, fix, or passing claim.

## Installation

```bash
m31a extensions install https://github.com/eshanized/m31a-verification-discipline
```

View on the [M31A Extension Catalogue](https://m31a.tonmoyinfrastructure.org/extensions/m31a-verification-discipline) or browse interactively inside M31A via `/extensions explore`.

Manage the installed extension with:

```bash
m31a extensions list
m31a extensions update m31a-verification-discipline
m31a extensions uninstall m31a-verification-discipline
```

## Usage Examples

- `"Verify that the release build and test suite actually pass before summarizing"` → activates `verification-before-completion`
- `"Check whether our bug fix really resolved the regression"` → enforces fresh reproduction & test output before claiming success

Inspect loaded skills with:

```bash
m31a skills list
```

## Prerequisites & Configuration

- **Prerequisites**: M31A (`>=0.2.4`).
- **Configuration**: None required.

## Compatibility

- Pure Markdown `SKILL.md` with no scripts, hooks, or MCP servers; compatible with M31A's `loadSkillsFromDir` and `activate_skill`.

## Upstream Attribution

Authored by **Jesse Vincent** and redistributed from:

- Repository: https://github.com/obra/superpowers
- Upstream path: `skills/verification-before-completion`
- Upstream commit: `22f0b463e7a5e579904dd6211a520321035526f7`
- See [`UPSTREAM.md`](./UPSTREAM.md) for provenance details.

## License

MIT License — Copyright (c) 2025 Jesse Vincent. See [`LICENSE`](./LICENSE).

## Security Considerations

- Contains Markdown instructions only; executes no scripts or network requests on its own.
- All shell/test commands suggested during use remain governed by M31A's approval modes, workspace trust, and policy engine.
