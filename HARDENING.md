<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--issue-metrics/v5.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--issue-metrics/v5.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA256 digest: `image: "docker://ghcr.io/github-community-projects/issue_metrics:v4"`. Anyone who can push to that tag can change what runs. Pin it as ghcr.io/github-community-projects/issue_metrics@sha256:<digest> # v4.

Locations:

- `action.yml:7`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1fcb20f..69abe70 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,7 @@ author: "github"
 description: "A GitHub Action to report out issue metrics"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/issue_metrics:v4"
+  image: "docker://ghcr.io/github-community-projects/issue_metrics:v4@sha256:8a38489d7fcd68792af2956a1da35d56582a09b754bc94b4809eb79ae699de98"
 branding:
   icon: "check-square"
   color: "white"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned the image in runs.image to its digest. The line now reads docker://ghcr.io/github-community-projects/issue_metrics:v4@sha256:8a38489d7fcd68792af2956a1da35d56582a09b754bc94b4809eb79ae699de98. I looked up the digest with lookup_container_digest, and it is the same one the previous harden used. The docker:// scheme and the v4 tag stay in place. That one edit to action.yml covers both findings.

