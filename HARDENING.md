<!-- markdownlint-disable -->

# Hardening Report: Justintime50--homebrew-releaser/v3.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Justintime50--homebrew-releaser/v3.2.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: docker://justintime50/homebrew-releaser:3.2.1`. Pin it to an immutable digest, e.g. `docker://justintime50/homebrew-releaser@sha256:<digest> # 3.2.1`.

Locations:

- `action.yml:95`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b860e04..eba8414 100644
--- a/action.yml
+++ b/action.yml
@@ -88,7 +88,7 @@ inputs:
     default: 'false'
 runs:
   using: docker
-  image: docker://justintime50/homebrew-releaser:3.2.1
+  image: docker://justintime50/homebrew-releaser@sha256:54161ddccdcb64d16209a6a6b0c9512f71ff106542b45e6f5ac03108d11723b7 # 3.2.1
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

Pinned runs.image to docker://justintime50/homebrew-releaser:3.2.1@sha256:54161ddccdcb64d16209a6a6b0c9512f71ff106542b45e6f5ac03108d11723b7. I got the digest from the registry lookup, and it matches the one in the previous harden. The docker:// scheme and the 3.2.1 tag stay in the reference. Docker args were left as upstream had them.

