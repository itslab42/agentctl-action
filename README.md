# agentctl-action

GitHub Action that runs [`agentctl`](https://github.com/itslab42/agentctl) in CI to verify your
AI agent configs stay in sync with the `.ai/` source directory. Fails the build when generated
files have drifted.

## Quick start

```yaml
# .github/workflows/ci.yaml
name: CI
on: [push, pull_request]

jobs:
  agent-config:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check agent configs
        uses: itslab42/agentctl-action@v1
        with:
          command: check # default
```

If the generated runtime configs (`.claude/`, `.codex/`, `.cursor/`, `.kiro/`, `.opencode/`) no
longer match `.ai/`, the step exits non-zero and the job fails.

## Usage

### Default: `check`

`command` defaults to `check`, so this is the minimal usage:

```yaml
- uses: actions/checkout@v4
- uses: itslab42/agentctl-action@v1
```

### Status summary

```yaml
- uses: actions/checkout@v4
- name: Agent config status
  uses: itslab42/agentctl-action@v1
  with:
    command: status
```

### Cross-runtime audit

```yaml
- uses: actions/checkout@v4
- name: Cross-runtime audit
  uses: itslab42/agentctl-action@v1
  with:
    command: audit
    fail-on-advisory: true
```

### Pin the agentctl version

```yaml
- uses: actions/checkout@v4
- uses: itslab42/agentctl-action@v1
  with:
    version: 0.4.0
```

### Monorepo / custom directory

```yaml
- uses: actions/checkout@v4
- uses: itslab42/agentctl-action@v1
  with:
    working-directory: packages/app
```

## Inputs

| Input               | Default   | Description                                                                    |
| ------------------- | --------- | ------------------------------------------------------------------------------ |
| `command`           | `check`   | agentctl command to run: `check`, `status`, or `audit`.                        |
| `version`           | `latest`  | agentctl version to run via `npx` (npm dist-tag or version, e.g. `v1`, `0.4.0`). |
| `fail-on-advisory`  | `false`   | For `audit`, fail on advisory-only (non-critical) differences.                 |
| `working-directory` | `.`       | Directory to run agentctl in (where the `.ai/` source lives).                  |
| `node-version`      | `22`      | Node.js version used to run agentctl.                                          |

## Exit codes

The action propagates agentctl's exit code:

- `0` — configs are in sync (or no divergences for `audit`).
- `1` — drift detected (`check`/`status`) or divergences found (`audit`).
- `2` — invalid `command` input.

## How it works

This is a composite action. It sets up Node.js, then runs:

```bash
npx @lab42/agentctl@<version> <command> [--fail-on-advisory]
```

`--fail-on-advisory` is only appended when `command: audit` and `fail-on-advisory: true`.

## Versioning

Release tags track agentctl versions. Use the floating major tag `@v1` for automatic patch/minor
updates, or pin an exact tag such as `@v1.0.0` for reproducible builds.

## License

[Apache-2.0](./LICENSE)
