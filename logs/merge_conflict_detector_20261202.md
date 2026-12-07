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


## Current shared implementation — P8

The receiving target for this PR is now central commit `815472862ddc38564816363f1d7d98a9a83306dd`,
built from implementation source `521a9fdce31ffec7995f66caf545c18e4e472024`. This supersedes the
prior receiving pin recorded above; earlier native validation and limitations
remain historical evidence for the unchanged consumer application source.

The current generated caller has SHA-256 `b37f2d2dc9529984fa4344798b0f81b156fff1c3ef44cacbc79c99b020fb33f1`
and Git blob `b6026f5074633270fee39c09e35364cf480eca6d`. Its parsed observer contract passed with
both immutable references matching, one read-only job and no inherited secrets.
The shared provider adds bounded query-size recovery while retaining complete
pagination and the existing request, time and byte limits. Fresh hosted checks
on this resulting PR head and receiving-branch delivery remain required.
