# Merge conflict detector adoption — 2 December 2026

The user authorised a shared conflict workflow, starting with repositories with
confirmed conflicts. This repository's initial census includes existing open PRs
with provider-confirmed conflicts. Those PRs retain their owners and acceptance
requirements.

This scoped change adds one read-only GitHub Actions caller. It observes PR
lifecycle changes, main-branch pushes, requested/completed workflows, daily
catch-up and manual dispatch. The implementation and runtime stay in
`edithatogo/repository-standards`, pinned to the same full commit in both the
reusable-workflow reference and source checkout input.

The caller uses contents/PR reads, inherits no secrets and does not execute this
repository's code. It prepares bounded native/JSON proposals and records semantic
conflicts for a future qualified agent route. It cannot update PR branches,
merge a PR, publish datasets or alter the source-rights/security workflows.

Local verification checks the generated YAML, immutable pin equality, permitted
events and permissions. Hosted receiving-event observations are recorded on the
delivery PR. File presence alone does not prove `pull_request_target` coverage;
the effective GitHub event policy may limit that event, and scheduled catch-up is
retained. Central scans cover public repositories; private source is not routed
through public artifacts.

The caller pins central candidate `aeacff32cb94f989d5bd8a6b71ae4721b1fbaac1`.
Central PR #270 must pass qualification and be accepted before this consumer is
merged. Consumer CI and an actual receiving detector run are distinct evidence.
