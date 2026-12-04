# Go monorepo module with `/vN` suffix: no release notes

Reproduction for https://github.com/renovatebot/renovate/discussions/48255
(fix: https://github.com/renovatebot/renovate/pull/48343).

## Setup

- `go.mod` requires `cloud.google.com/go/pubsub/v2 v2.6.2`.
- The module lives in the `googleapis/google-cloud-go` monorepo, with tags like `pubsub/v2.7.0`
  (the Go module subdirectory tag prefix excludes the `/v2` suffix).

## Current behavior

Renovate opens a PR for `v2.6.2` -> `v2.7.0` with the correct source link, but **no "Release Notes" section**.
The trailing name segment is computed as `v2` instead of `pubsub`, so tag `pubsub/v2.7.0` never matches.

## Expected behavior

The PR body contains the release notes of the GitHub release `pubsub/v2.7.0`.

## Control

`cloud.google.com/go/pubsub v1.x` (no suffix) does get release notes.
