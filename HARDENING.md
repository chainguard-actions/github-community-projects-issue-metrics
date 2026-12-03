<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--issue-metrics/v5.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--issue-metrics/v5.0.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image references a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/github-community-projects/issue_metrics:v4"`. Pin to an image digest (e.g. ghcr.io/github-community-projects/issue_metrics@sha256:<digest> # v4).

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

Pinned runs.image to the digest the registry returned for the v4 tag. The docker:// scheme and the v4 tag are kept inline: docker://ghcr.io/github-community-projects/issue_metrics:v4@sha256:8a38489d7fcd68792af2956a1da35d56582a09b754bc94b4809eb79ae699de98. This is the same digest the previous harden used. Upstream's action.yml points at the floating v4 tag rather than v5.0.3, so the pin fixes whatever v4 points to today. I kept upstream's tag and did not check for a v5.0.3 image.

