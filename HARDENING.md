<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v5.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v5.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses a version tag instead of a full 40-character commit SHA: `uses: astral-sh/setup-uv@v10.4.2`. Whoever controls that tag can move it to different code, so the action's supply chain is not fixed.

Locations:

- `action.yml:98`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned astral-sh/setup-uv@v10.4.2 to commit SHA 36300bab3f61b84e19f32b6bd26b7897f3c7e951 (# v10.4.2) in action.yml.

