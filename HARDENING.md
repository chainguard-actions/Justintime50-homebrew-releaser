<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v4.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v4.0.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose image uses a mutable tag rather than a SHA256 digest: `image: docker://justintime50/homebrew-releaser:4.0.2`. Anyone who can push to that tag can change the image, which is a supply-chain risk. Fix: pin it to a digest, e.g. `docker://justintime50/homebrew-releaser@sha256:<digest> # 4.0.2`.

Locations:

- `action.yml:99`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://justintime50/homebrew-releaser:4.0.2@sha256:0f0edf0afb2bade6612ef8471c19be39258b6c38e433ac8f1df2b002ca68dbbf (kept docker:// scheme and tag inline). Docker args left unchanged.

