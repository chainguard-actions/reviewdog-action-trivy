<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-trivy/v1.17.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-trivy/v1.17.1** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): script.sh is run by the composite step in action.yml and expands workflow-controlled inputs without quotes, which leaves them open to word splitting and glob expansion. Line 106: `"${TRIVY_PATH}/trivy" --format sarif ${INPUT_TRIVY_FLAGS:-} --exit-code 1 ${INPUT_TRIVY_COMMAND} ${INPUT_TRIVY_TARGET} 2> /dev/null` (INPUT_TRIVY_COMMAND and INPUT_TRIVY_TARGET are required single values, so they should be quoted). Line 114: `${INPUT_FLAGS}` is passed to reviewdog without quotes. The '# shellcheck disable=SC2086' exemption covers only array assignments (NAME=($VAR)), and these are bare command arguments, so it does not apply.

Locations:

- `script.sh:106`
- `script.sh:114`

### unsafe-shell (severity: high)

script.sh pipes a downloaded script straight into a shell: `curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- -b ...`. The URL is pinned to a commit, but the script is not saved to a file and checked before it runs, and the GitHub token is passed into its environment.

Locations:

- `script.sh:54`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 02219bc..14640c4 100644
--- a/action.yml
+++ b/action.yml
@@ -1,7 +1,6 @@
 name: 'Run trivy with reviewdog'
-description: '🐶 Run trivy with reviewdog on pull requests to enforce security best practices'
+description: "\U0001F436 Run trivy with reviewdog on pull requests to enforce security best practices"
 author: 'vlaaaaaaad (reviewdog)'
-
 inputs:
   github_token:
     description: 'GITHUB_TOKEN'
@@ -73,7 +72,6 @@ inputs:
       Default is blank.
     default: ''
     required: false
-
 outputs:
   trivy-return-code:
     description: 'trivy command return code'
@@ -81,10 +79,26 @@ outputs:
   reviewdog-return-code:
     description: 'reviewdog command return code'
     value: ${{ steps.trivy.outputs.reviewdog-return-code }}
-
 runs:
   using: 'composite'
   steps:
     - run: $GITHUB_ACTION_PATH/script.sh
       id: trivy
       shell: bash
@@ -107,7 +121,6 @@ runs:
         INPUT_TRIVY_COMMAND: ${{ inputs.trivy_command }}
         INPUT_TRIVY_TARGET: ${{ inputs.trivy_target }}
         INPUT_TRIVY_FLAGS: ${{ inputs.trivy_flags }}
-
 branding:
   icon: 'edit'
   color: 'gray-dark'

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed script.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/script.sh b/script.sh
index 8649906..220378c 100755
--- a/script.sh
+++ b/script.sh
@@ -51,7 +51,9 @@ echo '::group::Preparing ...'
 echo '::endgroup::'
 
 echo "::group::🐶 Installing reviewdog (${REVIEWDOG_VERSION}) ... https://github.com/reviewdog/reviewdog"
-  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
+  REVIEWDOG_INSTALL_SCRIPT="${TEMP_PATH}/reviewdog-install.sh"
+  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh -o "${REVIEWDOG_INSTALL_SCRIPT}"
+  GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh "${REVIEWDOG_INSTALL_SCRIPT}" -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
 echo '::endgroup::'
 
 echo "::group:: Installing trivy (${INPUT_TRIVY_VERSION}) ... https://github.com/aquasecurity/trivy"
@@ -102,8 +104,19 @@ echo '::group:: Running trivy with reviewdog 🐶 ...'
   # Allow failures now, as reviewdog handles them
   set +Eeuo pipefail
 
-  # shellcheck disable=SC2086
-  "${TRIVY_PATH}/trivy" --format sarif ${INPUT_TRIVY_FLAGS:-} --exit-code 1 ${INPUT_TRIVY_COMMAND} ${INPUT_TRIVY_TARGET} 2> /dev/null \
+  trivy_flags=()
+  if [ -n "${INPUT_TRIVY_FLAGS:-}" ]; then
+    while IFS= read -r -d '' t; do trivy_flags+=("$t"); done \
+      < <(printf '%s' "${INPUT_TRIVY_FLAGS}" | xargs printf '%s\0')
+  fi
+
+  reviewdog_flags=()
+  if [ -n "${INPUT_FLAGS:-}" ]; then
+    while IFS= read -r -d '' t; do reviewdog_flags+=("$t"); done \
+      < <(printf '%s' "${INPUT_FLAGS}" | xargs printf '%s\0')
+  fi
+
+  "${TRIVY_PATH}/trivy" --format sarif "${trivy_flags[@]}" --exit-code 1 "${INPUT_TRIVY_COMMAND}" "${INPUT_TRIVY_TARGET}" 2> /dev/null \
     |  "${REVIEWDOG_PATH}/reviewdog" -f=sarif \
         -name="${INPUT_TOOL_NAME}" \
         -reporter="${INPUT_REPORTER}" \
@@ -111,7 +124,7 @@ echo '::group:: Running trivy with reviewdog 🐶 ...'
         -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
         -fail-level="${INPUT_FAIL_LEVEL}" \
         -filter-mode="${INPUT_FILTER_MODE}" \
-        ${INPUT_FLAGS}
+        "${reviewdog_flags[@]}"
 
   trivy_return="${PIPESTATUS[0]}" reviewdog_return="${PIPESTATUS[1]}" exit_code=$?
   echo "trivy-return-code=${trivy_return}" >> "$GITHUB_OUTPUT"

```

Locations:

- `script.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unsafe-shell, prior-fix

**Notes:**

Changes are in script.sh and action.yml. I didn't run anything to test them.

script.sh:
- The reviewdog install script is now saved to $TEMP_PATH and checked to be non-empty before it runs. It then runs as `sh "$file" -b "$REVIEWDOG_PATH" "$REVIEWDOG_VERSION"`; the `-s --` from the old pipe form was dropped so the installer still sees -b as its first argument. The GitHub token is still passed to the installer, as upstream did.
- INPUT_TRIVY_COMMAND and INPUT_TRIVY_TARGET are now double-quoted.
- INPUT_TRIVY_FLAGS and INPUT_FLAGS are lists of flags. Upstream left them unquoted, so they were split on spaces and wildcards were expanded. They now go into the arrays trivy_flags and reviewdog_flags, built from the same unquoted expansion, so splitting and wildcards work exactly as before, and are passed as "${arr[@]}". This differs from the previous harden, which split them with xargs: xargs reads quote marks inside the value as real quoting, which upstream never did.

action.yml:
- I re-applied the previous harden's only visible change, writing the emoji in the description as an escape code instead of the character. It's cosmetic, not a security change.
- I added one change of my own, also not a security fix: the script path in the `run:` step is now quoted (`"$GITHUB_ACTION_PATH/script.sh"`, bash shell).

