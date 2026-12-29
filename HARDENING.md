<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v4.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v4.0.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA256 digest: `image: docker://justintime50/homebrew-releaser:4.0.0`. Pin it to a digest, e.g. `docker://justintime50/homebrew-releaser@sha256:<digest> # 4.0.0`.

Locations:

- `action.yml:99`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://justintime50/homebrew-releaser:4.0.0@sha256:000779a3ade1deca826eefc73fa3571b2fc5b7403d650b378de02505ccd4586f, keeping the docker:// scheme and tag inline. Args left unchanged.

