# Contributing to Bomly

Thanks for helping improve Bomly.

By participating in Bomly projects, you agree to follow our
[Code of Conduct](CODE_OF_CONDUCT.md). To report a security vulnerability,
follow the [Security Policy](SECURITY.md) instead of opening a public issue.

## Project Focus

- `bomly-cli` is the command-line tool and MCP server. Changes there usually
  need Go tests and user-facing docs when behavior changes.
- `bomly-sdk` is the public contract for building Bomly components and managed
  plugins. Changes there need tests and care for compatibility, because the
  CLI and every plugin pin it.
- `bomly-guard` is the GitHub Action wrapper around `bomly diff`. Changes there
  usually need shell, JavaScript, and action behavior checks.
- `bomly-plugin-*` repositories hold detectors, matchers, auditors, and
  analyzers built on the SDK. Some are built into the CLI; others are example
  managed plugins. Start a new plugin from `bomly-plugin-template`.
- `example-*` repositories, and the `WebGoat` fork, are test fixtures. They may
  intentionally keep unusual dependency state for scanner coverage; some are
  pinned and must not have their dependencies updated.

Each repository may have a local `CONTRIBUTING.md` or `AGENTS.md` with setup,
testing, release, or architecture details. Follow the local guide when it
exists.

## Before Opening an Issue

- Search existing issues and discussions first.
- Use security reporting for vulnerabilities or sensitive findings.
- Include the affected repository, version or commit, platform, command or
  workflow snippet, and enough detail to reproduce the behavior.
- For Bomly CLI scans, include `bomly version` and relevant sanitized output.
- For Bomly Guard, include the action ref, event type, workflow snippet, and
  sanitized action logs.

## Pull Requests

- Keep changes focused and describe the user-visible effect.
- Add or update tests for new behavior and bug fixes.
- Update docs, examples, action inputs, or generated references when behavior
  changes.
- Prefer clear Conventional Commit-style titles such as `fix: handle empty SBOM
  input`, `feat: add detector selector`, or `docs: clarify Guard permissions`.
- Do not include secrets, credentials, private logs, or customer data in issues,
  pull requests, tests, or fixtures.

## Validation

Run the checks that match the repository you changed. Common examples:

- Bomly CLI: `make test`, or `make verify` for every CI check. CI runs the
  smoke suite once the pull request is approved.
- Bomly SDK: `make test lint`.
- Bomly Guard: `npm run lint:shell`, `npm run lint:js`, and `npm test`.
- Plugins: `go test ./...` and the repository build command.

If a check cannot run locally, note why in the pull request.

## Documentation

Bomly is a developer tool, so docs are part of the product. Update README files,
CLI docs, action examples, plugin guides, and generated references when behavior
or public interfaces change.
