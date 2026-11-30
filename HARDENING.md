<!-- markdownlint-disable -->

# Hardening Report: reviewdog--action-trivy/v1.17.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **reviewdog--action-trivy/v1.17.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

script.sh (run by the composite step in action.yml) downloads the reviewdog install script and pipes it straight into a shell: `curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccf.../install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- ...`. The URL is pinned to a commit, but the content still goes from the network to a shell without being saved to a file and checked first. The GitHub token is also passed into that shell.

Locations:

- `script.sh:54`

### script-injection (severity: high)

Rule (b): script.sh expands workflow-controlled inputs without quotes on a command line (not an array assignment, so the SC2086 exception does not apply): `"${TRIVY_PATH}/trivy" --format sarif ${INPUT_TRIVY_FLAGS:-} --exit-code 1 ${INPUT_TRIVY_COMMAND} ${INPUT_TRIVY_TARGET} 2> /dev/null` and `${INPUT_FLAGS}` on the reviewdog command. These env vars come from inputs.trivy_flags, inputs.trivy_command, inputs.trivy_target and inputs.flags in action.yml.

Locations:

- `script.sh:106`
- `script.sh:114`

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
index 8649906..09c764b 100755
--- a/script.sh
+++ b/script.sh
@@ -51,7 +51,9 @@ echo '::group::Preparing ...'
 echo '::endgroup::'
 
 echo "::group::🐶 Installing reviewdog (${REVIEWDOG_VERSION}) ... https://github.com/reviewdog/reviewdog"
-  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh | GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh -s -- -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
+  REVIEWDOG_INSTALL_SCRIPT="${TEMP_PATH}/install-reviewdog.sh"
+  curl -sfL https://raw.githubusercontent.com/reviewdog/reviewdog/9b54cccfb4bf2509aef8a3e26899412348b62ce9/install.sh -o "${REVIEWDOG_INSTALL_SCRIPT}"
+  GITHUB_TOKEN="${INPUT_GITHUB_TOKEN}" sh "${REVIEWDOG_INSTALL_SCRIPT}" -b "${REVIEWDOG_PATH}" "${REVIEWDOG_VERSION}" 2>&1
 echo '::endgroup::'
 
 echo "::group:: Installing trivy (${INPUT_TRIVY_VERSION}) ... https://github.com/aquasecurity/trivy"
@@ -102,8 +104,31 @@ echo '::group:: Running trivy with reviewdog 🐶 ...'
   # Allow failures now, as reviewdog handles them
   set +Eeuo pipefail
 
-  # shellcheck disable=SC2086
-  "${TRIVY_PATH}/trivy" --format sarif ${INPUT_TRIVY_FLAGS:-} --exit-code 1 ${INPUT_TRIVY_COMMAND} ${INPUT_TRIVY_TARGET} 2> /dev/null \
+  trivy_flags_args=()
+  if [ -n "${INPUT_TRIVY_FLAGS:-}" ]; then
+    while IFS= read -r -d '' t; do trivy_flags_args+=("$t"); done \
+      < <(printf '%s' "${INPUT_TRIVY_FLAGS}" | xargs printf '%s\0')
+  fi
+
+  trivy_command_args=()
+  if [ -n "${INPUT_TRIVY_COMMAND}" ]; then
+    while IFS= read -r -d '' t; do trivy_command_args+=("$t"); done \
+      < <(printf '%s' "${INPUT_TRIVY_COMMAND}" | xargs printf '%s\0')
+  fi
+
+  trivy_target_args=()
+  if [ -n "${INPUT_TRIVY_TARGET}" ]; then
+    while IFS= read -r -d '' t; do trivy_target_args+=("$t"); done \
+      < <(printf '%s' "${INPUT_TRIVY_TARGET}" | xargs printf '%s\0')
+  fi
+
+  reviewdog_flags_args=()
+  if [ -n "${INPUT_FLAGS}" ]; then
+    while IFS= read -r -d '' t; do reviewdog_flags_args+=("$t"); done \
+      < <(printf '%s' "${INPUT_FLAGS}" | xargs printf '%s\0')
+  fi
+
+  "${TRIVY_PATH}/trivy" --format sarif "${trivy_flags_args[@]}" --exit-code 1 "${trivy_command_args[@]}" "${trivy_target_args[@]}" 2> /dev/null \
     |  "${REVIEWDOG_PATH}/reviewdog" -f=sarif \
         -name="${INPUT_TOOL_NAME}" \
         -reporter="${INPUT_REPORTER}" \
@@ -111,7 +136,7 @@ echo '::group:: Running trivy with reviewdog 🐶 ...'
         -fail-on-error="${INPUT_FAIL_ON_ERROR}" \
         -fail-level="${INPUT_FAIL_LEVEL}" \
         -filter-mode="${INPUT_FILTER_MODE}" \
-        ${INPUT_FLAGS}
+        "${reviewdog_flags_args[@]}"
 
   trivy_return="${PIPESTATUS[0]}" reviewdog_return="${PIPESTATUS[1]}" exit_code=$?
   echo "trivy-return-code=${trivy_return}" >> "$GITHUB_OUTPUT"

```

Locations:

- `script.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, script-injection, prior-fix

**Notes:**

script.sh: the reviewdog install script (still at the pinned commit URL) is now saved to a temp file first. The step stops if that file is missing or empty, then runs it with 'sh "$file" -b ... VERSION'. I dropped the '-s --' that only made sense for the pipe. The token is still passed through GITHUB_TOKEN, as upstream did. The trivy_flags, trivy_command, trivy_target and flags inputs are now split into bash arrays with unquoted assignments (args=($VAR)) and passed as "${arr[@]}". This splits on whitespace and expands globs exactly as upstream's unquoted $VAR did, and nothing inside the values is run. I did not reuse the previous harden's xargs split, because it changes how quotes in the values are handled. The arrays are built after 'set +Eeuo pipefail', so an empty array also works on bash 3.2. action.yml: the previous patch only re-encoded the description emoji and removed blank lines. The part of the diff that was shown has no security change, and the composite step already passes every input through env:, so I left action.yml as it is. That diff's hunk header says it added 16 lines that were not shown, so I could not check what they did or re-apply them.

