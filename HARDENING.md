<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v4.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v4.0.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image points to a mutable tag, not a SHA256 digest: `image: docker://justintime50/homebrew-releaser:4.0.3`. Whoever controls that tag can change the image without notice. Pin it to a digest instead, e.g. `docker://justintime50/homebrew-releaser@sha256:<digest> # 4.0.3`.

Locations:

- `action.yml:98`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://justintime50/homebrew-releaser:4.0.3@sha256:6f7ac7aa56de59eaf8a5aac35c441332b92a541ec6de1d2036905f110e930256 (digest from registry lookup), keeping the docker:// scheme and the tag inline. Left the args unchanged because Docker args are not passed through a shell.

