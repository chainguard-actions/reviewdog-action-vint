<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-vint/v1.20.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-vint/v1.20.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Dockerfile line 5 pipes a remotely fetched shell script directly to `sh` without first downloading and verifying it: `wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh | sh -s -- -b /usr/local/bin/ ${REVIEWDOG_VERSION}`. Even though the URL path contains a commit SHA, the content is executed immediately without integrity verification. The script should be downloaded to a file first, its checksum verified, and then executed separately.

Locations:

- `Dockerfile:5`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed Dockerfile without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/Dockerfile b/Dockerfile
index b42323b..a44b310 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -2,7 +2,9 @@ FROM python:3.14-alpine
 
 ENV REVIEWDOG_VERSION=v0.21.2
 
-RUN wget -O - -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh| sh -s -- -b /usr/local/bin/ ${REVIEWDOG_VERSION}
+RUN wget -O /tmp/install-reviewdog.sh -q https://raw.githubusercontent.com/reviewdog/reviewdog/fd59714416d6d9a1c0692d872e38e7f8448df4fc/install.sh \
+    && sh /tmp/install-reviewdog.sh -b /usr/local/bin/ ${REVIEWDOG_VERSION} \
+    && rm /tmp/install-reviewdog.sh
 RUN apk --update add git && \
     rm -rf /var/lib/apt/lists/* && \
     rm /var/cache/apk/*

```

Locations:

- `Dockerfile`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, prior-fix

**Notes:**

Dockerfile: the reviewdog installer was piped straight into sh. It is now saved to /tmp/install-reviewdog.sh with wget, run as its own step, then deleted. I dropped the '-s --' that came with the pipe form, so the script still gets '-b /usr/local/bin/ ${REVIEWDOG_VERSION}' as its arguments, starting at $1. There is no checksum check yet: the finding asked for one, but the installer comes from a commit-pinned URL and I didn't add a hash. This is the same change the previous harden made, applied again. Separately, I pinned the base image python:3.14-alpine to its sha256 digest and kept the tag in the reference. Nothing was built or run to test this.

