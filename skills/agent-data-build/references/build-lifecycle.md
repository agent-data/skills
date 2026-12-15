# Follow a build without losing its identity

Use actual IDs returned by agent-data in place of the uppercase arguments below. Save the task, submission response, status responses, and event evidence together.

```bash
agent-data parse status PARSE_JOB_ID
agent-data parse events PARSE_JOB_ID --follow
```

Use the returned status, actions, polling guidance, error, and links to choose the next step. Following events can end when the agent session ends; check status again to determine publication. `--since-seq N` resumes event inspection from a saved sequence; the CLI also supports local event state. Read `parse events --help` for its resume options.

| Observed condition | Action |
|---|---|
| Build still running | Follow events or check status according to returned polling guidance. |
| Status offers resume | Resolve the blocker first. If the build is still needed, run `agent-data parse resume PARSE_JOB_ID` and follow the returned `parse_job_id`. |
| Stopped without an eligible continuation | Retain the error and status. Report the blocker and any prerequisite for further progress. |
| Public API reported ready/live | Read current docs and call the returned public API to verify publication and task fit. |

An eligible closed failure can produce a linked successor. Keep both IDs and follow its status. Save the continuation key printed on stderr. If the response is lost, check status for a successor first. To reconcile the same continuation, use `agent-data parse resume PARSE_JOB_ID --idempotency-key SAVED_KEY` with the original ID and key.

After an ambiguous start or revision response, inspect saved output and `agent-data parse list --help`, then use `parse list` and candidate job statuses to recover the build. Match source, task, and submission time. If identity remains ambiguous, report that uncertainty before launching another build.

Each `parse URL` invocation generates a fresh idempotency key. The CLI reuses it for its own transport retry. Running the command again generates a different key, even after a preview. For a saved public extension request, retain and reuse the complete payload and `requestId` as described in [agent-data-extend](../../agent-data-extend/SKILL.md).
