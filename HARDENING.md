<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v4.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v4.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag instead of a SHA digest: `image: docker://justintime50/homebrew-releaser:4.0.0`. Whoever controls that tag can change the image it points to. Pin it to a digest, e.g. `docker://justintime50/homebrew-releaser@sha256:<digest> # 4.0.0`.

Locations:

- `action.yml:101`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4279250..bda59d1 100644
--- a/action.yml
+++ b/action.yml
@@ -92,7 +92,7 @@ inputs:
     default: 'false'
 runs:
   using: docker
-  image: docker://justintime50/homebrew-releaser:4.0.0
+  image: docker://justintime50/homebrew-releaser:4.0.0@sha256:000779a3ade1deca826eefc73fa3571b2fc5b7403d650b378de02505ccd4586f
   args:
     - ${{ inputs.homebrew_owner }}
     - ${{ inputs.homebrew_tap }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://justintime50/homebrew-releaser:4.0.0@sha256:000779a3ade1deca826eefc73fa3571b2fc5b7403d650b378de02505ccd4586f (digest resolved via registry, matches prior harden). Kept docker:// scheme and inline tag; args left unchanged.

