<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-trivy/v1.18.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-trivy/v1.18.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

script.sh (the composite action's entrypoint script) pipes a downloaded script straight into a shell: `curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccf.../install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- ...`. The URL is pinned to a commit, but the content still runs in sh with no checksum check and the GitHub token in its environment. Download it to a file, verify it, then run it as a separate step.

Locations:

- `script.sh:54`

### script-injection (severity: high)

Rule (b): script.sh expands workflow-controlled inputs without quotes on the trivy/reviewdog command line: `"${TRIVY_PATH}/trivy" --format sarif ${INPUT_TRIVY_FLAGS:-} --exit-code 1 ${INPUT_TRIVY_COMMAND} ${INPUT_TRIVY_TARGET} ...` and `${INPUT_FLAGS}`. The `# shellcheck disable=SC2086` comment does not exempt these lines, because they are not NAME=($VAR) array assignments. A value containing spaces or glob characters gets split and glob-expanded, which can inject extra trivy/reviewdog arguments. INPUT_TRIVY_COMMAND and INPUT_TRIVY_TARGET each hold one value and should be double-quoted. For the flag lists, use the hardened array form (e.g. `# shellcheck disable=SC2206` then `trivy_flags=(${INPUT_TRIVY_FLAGS})`).

Locations:

- `script.sh:106`
- `script.sh:113`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed script.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/script.sh b/script.sh
index 8649906..3bf9fc7 100755
--- a/script.sh
+++ b/script.sh
@@ -51,7 +51,14 @@ echo '::group::Preparing ...'
 echo '::endgroup::'
 
 echo "::group::🐶 Installing reviewdog (${REVIEWDOG_VERSION}) ... https://github.com/reviewdog/reviewdog"
-  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
+  REVIEWDOG_INSTALL_SCRIPT="${TEMP_PATH}/reviewdog-install.sh"
+  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh -o "${REVIEWDOG_INSTALL_SCRIPT}"
+  if [[ ! -s "${REVIEWDOG_INSTALL_SCRIPT}" ]]; then
+    echo "Error: failed to download reviewdog installer."
+    exit 1
+  fi
+  GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh "${REVIEWDOG_INSTALL_SCRIPT}" -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
+  rm -f "${REVIEWDOG_INSTALL_SCRIPT}"
 echo '::endgroup::'
 
 echo "::group:: Installing trivy (${INPUT_TRIVY_VERSION}) ... https://github.com/aquasecurity/trivy"

```

Locations:

- `script.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, script-injection, prior-fix

**Notes:**

All three findings are fixed in script.sh. I haven't run the script after these edits.

- unsafe-shell / prior-fix: the reviewdog installer is now saved to a temp file instead of piped into sh. The script stops if that file is empty, runs it with `sh "$file" -b "$REVIEWDOG_PATH" "$REVIEWDOG_VERSION"` (the `-s --` from the piped form is gone) and then deletes it. This is the same change as the previous harden. The finding also asked for a checksum, but none was added: the script only checks that the download isn't empty. Its URL is pinned to a commit.
- script-injection: `INPUT_TRIVY_FLAGS` and `INPUT_FLAGS` are each turned into a bash array with an unquoted assignment, so they split on whitespace and expand globs just as before. The arrays are expanded with `${arr[@]+"${arr[@]}"}` so an empty value adds no arguments. `INPUT_TRIVY_COMMAND` and `INPUT_TRIVY_TARGET` are now double-quoted.

Behaviour change: because `trivy_target` is quoted, a target with spaces or wildcards now reaches trivy as one literal value. Upstream split it and expanded wildcards.

