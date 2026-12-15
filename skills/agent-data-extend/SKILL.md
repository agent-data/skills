---
name: agent-data-extend
description: >-
  Extend an existing agent-data API when it lacks capabilities needed for the
  user's task. Inspect the current API, describe the missing behavior, submit
  a public extension, and validate the published result.
metadata:
  version: "0.2.7-draft"
---

# Extend an agent-data API

Describe what the user needs to accomplish and what the current API is missing. Use [agent-data-cli](../agent-data-cli/SKILL.md) for setup and CLI usage.

## 1. Establish the gap

Reuse the API selected for the task, or use [agent-data-search](../agent-data-search/SKILL.md) to find it. Read `agent-data docs LISTING_ID` and check whether the current API already supports the workflow.

Use a real call when the gap depends on runtime behavior. Retain the request, response, and missing capability. Authentication failures, allowance errors, and timeouts require troubleshooting rather than additional API capabilities.

## 2. Describe the desired result

Write an [API brief](../agent-data-build/references/api-brief.md) covering the user's goal, what the API already enables, the missing behavior, and example uses that demonstrate the improvement. Include relevant real requests and results from the current API.

Choose the supported submission path.

| Change | Path |
|---|---|
| Compatible improvements to existing operations or new public endpoints | Saved extension request in step 3. |
| Revision by a platform administrator | Administrative revision in step 4. |
| Data from a different source with no suitable API | [agent-data-build](../agent-data-build/SKILL.md). |

Public extensions preserve existing calls. Extensions are free within the daily build allowance. Submit the work needed for the user's task without a separate approval step.

## 3. Submit a public extension

Inspect the target using its handle or listing UUID.

```bash
agent-data parse extension target API_REFERENCE
```

Save the response and compare `operations` with the gap. If `canStart` is false, report that new extensions are unavailable. The response may give no reason. Otherwise create `extension-request.json` using the [saved request format](references/saved-request.md). Copy `listingId` and `contractVersion` from the target, use a URL on `sourceHost` and put the brief in `prompt`. Generate one `requestId` and save the complete file.

```bash
agent-data parse extension submit extension-request.json --dry-run
```

The preview checks the request locally. To submit, run `agent-data parse extension submit extension-request.json`. Check `agent-data parse extension status REQUEST_ID` with the saved `requestId`, including after a timeout. If a retry is needed, reuse the **same complete payload unchanged**.

On `contract_changed`, refresh the docs and target, reassess the gap, and save a new request for the revised proposal. Preserve the rejected request. For other failures, use the returned error and status to determine the next action.

Follow a returned `buildId` through [build status and recovery](../agent-data-build/references/build-lifecycle.md). Acceptance alone leaves the outcome open. Wait for `state` to reach `published` before validating the improvement. Report any failure or cancellation.

## 4. Revise an API as a platform administrator

`parse revise` requires a platform administrator, even if older CLI help mentions ownership. Public contributors use step 3. For an administrative revision, confirm the source build is live or degraded with `agent-data parse status PARSE_JOB_ID`. Save the requested changes and example uses in `extension-task.md`.

```bash
agent-data parse revise PARSE_JOB_ID "$(cat extension-task.md)"
```

Save the returned build ID and follow [build status and recovery](../agent-data-build/references/build-lifecycle.md). If the submission response is lost, recover the build's identity before submitting again.

## 5. Validate the improvement

Read the published docs and run the requested workflows with real data, following [agent-data-build](../agent-data-build/SKILL.md) step 4. Confirm that the capability motivating the extension is usable.

Repeat representative existing calls affected by the change. Compare their documented behavior and record identity. Live source values can change between calls.

Retain full requests, responses, and diagnostics. Report the request/build ID, publication state, working calls, remaining gaps, and checks not performed. Use the improved API to complete the user's task.
