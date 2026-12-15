# Saved public extension request

Save `extension-request.json` as one JSON object containing exactly these five fields.

| Field | Value |
|---|---|
| `requestId` | Generate a UUID once, for example with Node's `crypto.randomUUID()`. |
| `listingId` | Copy the UUID from `parse extension target`. |
| `contractVersion` | Copy the exact string from the same response. |
| `url` | Use a complete HTTP or HTTPS URL on the target's source host. |
| `prompt` | Write one nonblank string describing the improvement. |

Use the [API brief](../../agent-data-build/references/api-brief.md) to explain the goal, existing workflow, missing capability, inputs, expected results and representative uses. The service combines this text with the current API contract and build instructions. If the combined request is too large, retain the complete brief and report the error.

Save the complete payload before submission. Reuse it unchanged when recovering an uncertain submission or retrying the same request. A changed proposal needs a new request ID and current target values. Retain the previous request and its outcome.
