# renovate-config

Renovate's organisation-wide settings for datum-cloud. Mend Renovate reads `org-inherited-config.json` here and applies it to every datum-cloud repository, underneath that repository's own config.

- Every repository gets the shared update policy in `datum-cloud/.github`, with or without a `renovate.json` of its own.
- Onboarding pull requests are off.
- `datum-cloud/infra` keeps its own policy: every update waits for dashboard approval and merges by hand.
- A repository opts out with a `renovate.json` that sets `"enabled": false`.

milo-os and datum-labs have the same setup in their own `renovate-config` repositories.
