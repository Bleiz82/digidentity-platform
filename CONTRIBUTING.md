# Contributing

Thank you for your interest in DigIdentity Platform.

## Current status

The repository is undergoing a licensing and release-readiness review. Until the distribution license is confirmed, please use public issues for feedback and bug reports rather than submitting copyrighted code or third-party assets.

## Reporting problems

Provide the commit SHA, operating system, Python or Node version, expected and actual behavior, minimal reproduction steps, and sanitized logs. State whether you used a mock provider, sandbox, or a live integration. Do not include credentials, tenant data, private conversations, or customer assets.

## Development checks

Reproduce the commands in README.md and the GitHub Actions workflows. Use synthetic fixtures and a disposable test database. For each change, describe its intended behavior, add regression tests, and identify any tests that were not run. Mock-provider tests do not establish live-service reliability.

Changes touching tenant boundaries, authorization, data retention, model tools or external side effects require explicit review and negative tests. Update the relevant architecture decision record when changing an architectural contract.

After licensing is resolved, contribution terms and a release process should be documented before accepting external code.
