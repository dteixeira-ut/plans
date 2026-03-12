# Development Plan - Active Sprint ToDo/Ready-to-Start Tickets

Date: 2026-03-12
Source board: https://user-testing.atlassian.net/jira/software/c/projects/RAD/boards/3336
Assignee filter: David Teixeira (`dteixeira-ut`)
Included statuses: To Do column (status category = To Do) or Ready to Start

## Ticket scope for this run

Only one ticket currently matches the required filter:

- `RAD-68938` - `[BK] Migrate FigmaPathLockFunction Lambda`

## Plan for RAD-68938

### Ticket description (Jira)

Migrate `update_path_lock` from `engines/ipf-engine/lambda_functions/figma_tracking_file.py` to TypeScript with behavior kept as close to the current Python Lambda as possible. The migrated function should preserve the existing event contract and lock-update logic: derive the `task_response_uuid`, post the desired lock state to the IPF Engine API, update the event based on the API response, increment the attempt counter, and return the updated event without adding new functionality.

Reference implementation:

```python
def update_path_lock(event, context):
    print("Updating Path Lock")
    task_uuid = event["task_uuid"]
    task_response_uuid = get_task_response_uuid(task_uuid, event["participant_uuid"])
    path_lock = event.get("path_lock", True)
    task_lock = ipf_engine_api.v1_post_task_figma_path_lock(
        task_uuid=task_uuid,
        task_response_uuid=task_response_uuid,
        running=path_lock,
    )
    print(json.dumps(task_lock))
    event["task_response_uuid"] = str(task_response_uuid)
    event["path_lock"] = (
        task_lock["task_response_uuid"] == event["task_response_uuid"]
        and task_lock["running"] is True
    )
    event["path_lock_attempts"] = event.get("path_lock_attempts", 0) + 1
    return event

def get_task_response_uuid(task_uuid: UUID, participant_uuid: UUID) -> UUID:
    return uuid5(NAMESPACE_DNS, f"{str(task_uuid)}_{str(participant_uuid)}")
```

### Acceptance criteria (Jira)

1. The TypeScript implementation preserves the current behavior of `update_path_lock`, including how it derives `task_response_uuid`, defaults and sends `path_lock`, evaluates the API response, updates the returned event, and increments `path_lock_attempts`.
2. The migration maintains parity with the existing Python implementation and tests, without adding new functionality, changing business logic, or introducing architectural changes outside the repository's established Lambda patterns.
3. If the repository or any referenced plan does not provide enough context to preserve behavior confidently, pause and ask the user for clarification before proceeding.

### Implementation plan (strictly from description + acceptance criteria)

1. Locate and read the current Python implementation in `engines/ipf-engine/lambda_functions/figma_tracking_file.py`, specifically `update_path_lock` and `get_task_response_uuid`.
2. Create a TypeScript migration of `update_path_lock` that keeps the same event contract and lock-update flow:
   - derive `task_response_uuid` from `task_uuid` and `participant_uuid` using the same UUID generation approach
   - default `path_lock` to `True` when missing
   - call the IPF Engine API to post lock state with `task_uuid`, `task_response_uuid`, and `running=path_lock`
   - set `event["task_response_uuid"]` to string form of the derived UUID
   - set `event["path_lock"]` based on response equality check plus `running is True`
   - increment `event["path_lock_attempts"]` by 1 (defaulting from 0)
   - return the updated event
3. Verify parity with existing Python behavior and tests; do not add new functionality, change business logic, or introduce architecture changes beyond existing Lambda patterns.
4. Stop and request clarification before implementation if repository context is insufficient to preserve behavior confidently.

### Clarification needed from user (to remove ambiguity before implementation)

1. Confirm the exact destination TypeScript file/module path for the migrated Lambda.
2. Confirm the required TypeScript test location and parity expectations (for example, whether to mirror existing Python tests one-to-one or meet another existing standard).
3. Confirm any required event/interface typing conventions for this Lambda so behavior is preserved without architectural deviation.
